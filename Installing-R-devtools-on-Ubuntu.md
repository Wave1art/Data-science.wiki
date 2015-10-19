There are a number of steps required to get devtools up and running on Ubuntu. 

The first step is to ensure that the various linux dependencies are updated; r dev tools
```bash
#Curl for open ssl
$ sudo apt-get install libcurl4-openssl-dev

#Install OpenSSl library (required before devtools will install correctly)
$ sudo apt-get install libssl-dev

#Install xml2 which appears to be required for rversions
$ sudo apt-get install libxml2-dev 

#Install/update dev tools
$ sudo apt-get install r-base-devel
```

Then it is possible to install devtools. This is not trivial as root admin rights are required to install the package. For this reason it is installed via the command line using the superuser rights
```bash
$ sudo su - -c "R -e \"install.packages('devtools', repos='http://cran.rstudio.com/')\""
```
This will install devtools into the root directory, making it available for all users at the same time.

The same can then also be done for many other, similarly important 

#Work around for installing packages that require elevated permissions 
For example GastroGraph's RS3 for connecting to Amazon S3. 

Use the command line approach noted above to install the package as root
```bash
$ sudo su - -c "R -e \"devtools::install_github("Gastrograph/RS3")\""
```


