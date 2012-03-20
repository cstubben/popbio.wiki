The following code will download the table of vital rates in [Appendix B](http://www.esapubs.org/archive/ecol/E091/011/appendix-B.htm) from 

Jacquemyn, H., R. Brys, E. Jongejans 2010. Seed limitation restricts
population growth in shaded populations of a perennial woodland
orchid. Ecology. 91:119-129.

	> url<-"http://www.esapubs.org/archive/ecol/E091/011/appendix-B.htm"
	> vr <- readHTMLTable(url, header=TRUE, which=1, col=c("character", rep("numeric",15)) )
	> vr[1:5,]
	   Site-Year      φ     υ    π     ε    σ1    σ2 σ3  σ4   σ5    σ6 γ53   γ54 γ64   γ65   γ56
	1 S1 '02-'03 32.375 0.019 6000 0.023 0.012 0.041  1 1.0 1.00 1.000   0 0.250   0 0.385 0.625
	2 S1 '03-'04 34.538 0.033 6000 0.023 0.027 0.050  1 0.8 1.00 1.000   0 0.500   0 0.125 0.769
	3 S1 '04-'05 32.200 0.019 6000 0.023 0.011 0.109  1 1.0 1.00 0.833   0 0.333   0 0.364 0.800
	4 S1 '05-'06 28.167 0.012 6000 0.023 0.000 0.044  1 1.0 1.00 0.923   0 0.500   0 0.077 1.000
	5 S1 '06-'07 33.000 0.030 6000 0.023 0.000 0.000  1 1.0 0.95 1.000   0 0.500   0 0.447 1.000


Create an expression listing vital rates from [equation 1](http://www.esajournals.org/doi/full/10.1890/08-2321.1) and include the code to format a square matrix.
The symbols in this expression must match the column names in the matrix of vital rates above in order for `eval` to work in the next code block.

	> op <- expression(matrix2(  c(
	0,  0,  0,          0,              0,          φ*υ*π*ε,
	σ1, 0,  0,          0,              0,          0,
	0,  σ2, 0,          0,              0,          0,
	0,  0,  σ3*(1-γ53), σ4*(1-γ54-γ64), 0,          0,
	0,  0,  σ3*γ53,     σ4*γ54,         σ5*(1-γ65), σ6*γ56,
	0,  0,  0,          σ4*γ54,         σ5*γ65,     σ6*(1-γ56)
	), 
	  c("pcorm", "tuber", "sdlng", "juv", "nonfl", "flwer")
	  )
	)

Evaluate the R expression using a list of vital rates from a single site (which are listed by rows, ignoring the first column)

	> eval(op, as.list(vr[1,-1]) )
	      pcorm tuber sdlng  juv nonfl    flwer
	pcorm 0.000 0.000     0 0.00 0.000 84.88725
	tuber 0.012 0.000     0 0.00 0.000  0.00000
	sdlng 0.000 0.041     0 0.00 0.000  0.00000
	juv   0.000 0.000     1 0.75 0.000  0.00000
	nonfl 0.000 0.000     0 0.25 0.615  0.62500
	flwer 0.000 0.000     0 0.25 0.385  0.37500

Or split the vital rates and create a list of all 36 matrices.

	> orpu <- lapply( split(vr[,-1], 1:36), function(x) eval(op, as.list(x)))
	> names(orpu)<- gsub("'", "", vr[,1])
	> orpu[1:4]
	$`S1 02-03`
	      pcorm tuber sdlng  juv nonfl    flwer
	pcorm 0.000 0.000     0 0.00 0.000 84.88725
	tuber 0.012 0.000     0 0.00 0.000  0.00000
	sdlng 0.000 0.041     0 0.00 0.000  0.00000
	juv   0.000 0.000     1 0.75 0.000  0.00000
	nonfl 0.000 0.000     0 0.25 0.615  0.62500
	flwer 0.000 0.000     0 0.25 0.385  0.37500
	
	$`S1 03-04`
	      pcorm tuber sdlng juv nonfl    flwer
	pcorm 0.000  0.00     0 0.0 0.000 157.2861
	tuber 0.027  0.00     0 0.0 0.000   0.0000
	sdlng 0.000  0.05     0 0.0 0.000   0.0000
	juv   0.000  0.00     1 0.4 0.000   0.0000
	nonfl 0.000  0.00     0 0.4 0.875   0.7690
	flwer 0.000  0.00     0 0.4 0.125   0.2310
	
	$`S1 04-05`
	      pcorm tuber sdlng   juv nonfl   flwer
	pcorm 0.000 0.000     0 0.000 0.000 84.4284
	tuber 0.011 0.000     0 0.000 0.000  0.0000
	sdlng 0.000 0.109     0 0.000 0.000  0.0000
	juv   0.000 0.000     1 0.667 0.000  0.0000
	nonfl 0.000 0.000     0 0.333 0.636  0.6664
	flwer 0.000 0.000     0 0.333 0.364  0.1666
	
	$`S1 05-06`
 	     pcorm tuber sdlng juv nonfl    flwer
	pcorm     0 0.000     0 0.0 0.000 46.64455
	tuber     0 0.000     0 0.0 0.000  0.00000
	sdlng     0 0.044     0 0.0 0.000  0.00000
	juv       0 0.000     1 0.5 0.000  0.00000
	nonfl     0 0.000     0 0.5 0.923  0.92300
	flwer     0 0.000     0 0.5 0.077  0.00000

And create some plots

     > dotchart(sort(sapply(orpu, lambda)), pch=16, xlab="Growth rate")
     > abline(v=1, lty=3)




