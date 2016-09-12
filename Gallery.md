Here are some examples of ways of parallelizing code.

# Reproducible results with RNGs
In a non-parallel program it is easy to get reproducible results when using random number generators by setting the initial seed. When parallelized, it is also advantageous to have the results reproducible no matter the number of clusters. To do this, provide the seed for each repetition. The easiest way to do this is to save your data to a (temp) file and construct the in-memory dataset as the seeds for all the repetitions. `parallel` will then split that up among the clusters. 

## Outline
```
set seed 1337 //whatever is your normal strategy for fixing the seed
cap program drop do_work
program do_work
	args main_data
	local num_rep = _N
	tempname seeds
	mkmat seed, matrix(`seeds')
	use "`main_data'", clear
	forval i=1/`num_rep'{
		set seed `=`seeds'[`i',1]'
		//do the work and return the data!
	}
end

tempfile maindata
save "`maindata'"
drop _all
gen long seed = .
qui set obs `reps'
replace seed = int((-1*`c(minlong)'-1)*runiform()) //for a number in the range of -set seed-
local final_seed = c(seed)
parallel, program(do_work): do_work "`maindata'"
mata: rseed(st_local("final_seed")) //-set seed `final_seed'- makes a mess on the screen with strL RNG states
```

## Example with bootstrapping
```
set seed 1337
sysuse auto, clear
parallel setclusters 2
local reps 99

cap program drop do_work
program do_work
	args main_data
	local num_rep = _N
	tempname tasks pfile
	mkmat n seed, matrix(`tasks')
	qui use "`main_data'", clear
	tempfile estimates
	postfile `pfile' long(n seed) float(b_mpg) using "`estimates'"
	forval i=1/`num_rep'{
		local this_seed = `tasks'[`i',2]
		set seed `this_seed'
		preserve
		bsample
		qui reg price mpg
		post `pfile' (`=`tasks'[`i',1]') (`this_seed') (_b[mpg])
		restore
	}
	postclose `pfile'
	use "`estimates'", clear
end

tempfile maindata
save "`maindata'"
drop _all
gen long seed = .
qui set obs `reps'
replace seed = int((-1*`c(minlong)'-1)*runiform()) //for a number in the range of -set seed-
gen long n=_n
local final_seed = c(seed)
parallel, program(do_work): do_work "`maindata'"
mata: rseed(st_local("final_seed")) //-set seed `final_seed'- makes a mess on the screen with strL RNG states
sort n
```

# Generalized Append
If your data named in an easy manner then `parallel append` can help. A more general solution is sketched out here. First, we review a simple application of `parallel append`.

```
//files 2008_01/income.dta, ..., 2012_12/income.dta
program def myprogram
	gen female = (gender == "female")
	collapse (mean) income, by(female) fast
end
parallel append, do(myprogram) prog(myprogram) e("%g_%02.0f/income.dta, 2008/2012, 1/12")
```

Here is a more general solution. It requires the user to be able to load the names of the files into the current data
```
//Load files names into the variable filenames (this will depend on the use-case).
program def myprogram2
	local N = _n
	tempfile accumulated
	forval i=1/`N'{
		preserve
		local fn = filename[`i']
		use "`fn'", clear

		//do the real work
		gen female = (gender == "female")
		collapse (mean) income, by(female) fast

		cap append `accumulated'
		save `accumulated', replace
		restore
	}
	use `accumulated', clear
end
parallel prog(myprogram2) : myprogram2
```


# Parallelizing a module
Check for parallel program and NUM clusters global

# Other projects using `parallel`

- _EVENTSTUDY2_: Stata module to perform event studies with complex test statistics https://ideas.repec.org/c/boc/bocode/s458086.html

- _MIPARALLEL_: Stata module to perform parallel estimation for multiple imputed datasets https://ideas.repec.org/c/boc/bocode/s457822.html

