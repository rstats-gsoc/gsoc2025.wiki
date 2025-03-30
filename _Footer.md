How do I create a new R package using Writing R Extensions?


A great question!

To create a new R package, you'll need to follow these steps:

1. **Create a directory for your package**: Start by creating a new directory for your package. 
The convention is to use the package name in lowercase, separated by underscores (e.g., 
mypackage). This will be the top-level directory that contains all the files and directories 
for your package.
2. **Set up the basic directory structure**: Inside your package directory, create the 
following subdirectories:
	* R: This is where you'll put your R code files (e.g., scripts, functions).
	* man: This is where you'll put your package's documentation files (more on this later).
	* data: This is an optional directory where you can store data files that are used by your 
package.
3. **Create the DESCRIPTION file**: The DESCRIPTION file contains metadata about your 
package, such as its name, version, and dependencies. Create a file named DESCRIPTION in the 
top-level directory of your package with the following format:
makefile
Package: mypackage
Version: 0.1
License: GPL (>= 2)
Authors@R: 
Description: A brief description of my package.
Depends: R (>= 3.5.0)
Imports: stats, graphics
LinkingTo: 
Suggests: knitr, rmarkdown
OperatingSystem: windows/mac/unix
URL: https://mywebsite.com/mypackage
BugReports: https://github.com/myusername/mypackage/issues

4. **Create the NAMESPACE file**: The NAMESPACE file specifies which R files and functions 
are exported by your package. Create a file named NAMESPACE in the top-level directory of 
your package with the following format:
r
exportPattern("^[[:alnum:]]+\\.[Rr]$"

This tells R to export all R files (i.e., those ending in .R) that are contained within the 
R directory.
5. **Write your R code**: Create new R files in the R directory and write your package's 
functions, scripts, and other code.

**Documentation**

To create documentation for your package, you'll need to:

1. **Create a man directory**: Inside your package directory, create a man directory to 
hold your package's manual pages.
2. **Write R Markdown files**: Create R Markdown files (.Rmd) in the man directory that 
describe each function or topic in your package. These files will be converted to HTML and 
other formats when you build your package.
3. **Use Roxygen comments**: In your R code files, use Roxygen comments (#') to document your 
functions and other components. These comments will be extracted and used to generate the 
manual pages.

**Building and testing**

To build and test your package:

1. **Run R CMD build**: From the top-level directory of your package, run the command R CMD 
build . to create a source package (.tar.gz file).
2. **Run R CMD check**: Run the command R CMD check mypackage-0.1.tar.gz to test your 
package for errors and warnings.
3. **Package vignettes**: If you have R Markdown files in your package, run R -e 
"rmarkdown::render('vignette.Rmd')" to render them into HTML.

**Uploading to CRAN**

To upload your package to the Comprehensive R Archive Network (CRAN):

1. **Register with CRAN**: Fill out the [CRAN package registration 
form](https://cran.r-project.org/web/submitPackage.html).
2. **Prepare your package for submission**: Ensure that your package meets all of CRAN's 
requirements, including a valid DESCRIPTION file and proper documentation.
3. **Upload your package**: Follow the instructions on the CRAN website to upload your package.

That's it! With these steps, you should be able to create a new R package using the guidelines 
from Writing R Extensions.