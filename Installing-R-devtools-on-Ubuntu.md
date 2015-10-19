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

Then it is possible to install devtools using the R console:
```r
install.packages("devtools")
```

