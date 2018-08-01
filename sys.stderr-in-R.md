★★★★   
https://cran.r-project.org/web/packages/tryCatchLog/vignettes/tryCatchLog-intro.html   


@@@@@@@@@@@@@@
sys.stderr in R   

https://stackoverflow.com/questions/1109017/how-do-you-print-to-stderr-in-r   

https://github.com/crazyhottommy/phantompeakqualtools/blob/master/run_spp.R   


https://www.gastonsanchez.com/r4strings/formatting.html   
# especifying 'sep'
cat(my_string, "with R", sep=" =) ")   
#> programming with data is fun =) with R


#v <- function(...) cat(sprintf(...), sep='', file=stderr())   
v <- function(name, age) cat(sprintf("your name: %s  your age: %d\n", name, age), sep='', file=stderr())   

name <- "ko" 
age <- 50

v(name, age)
# your name: ko  your age: 50


http://www.win-vector.com/blog/2012/10/error-handling-in-r/


@@ tryCatchLog   
https://cran.r-project.org/web/packages/tryCatchLog/vignettes/tryCatchLog-intro.html   

