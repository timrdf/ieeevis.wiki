### What is first

* This project uses [Prizms](https://github.com/timrdf/prizms) to retrieve, organize, and transform its data into Linked Data.

### What we will cover

### Let's get to it

We use the following parameters to the Prizms [install script](https://github.com/timrdf/prizms/wiki/Installing-Prizms).

```
lebot@ieeevis:~/opt$ pushd prizms/; git pull; popd
lebot@ieeevis:~/opt$ prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --my-email timrdf@gmail.com --proj-user ieeevis --repos git@github.com:timrdf/ieeevis.git --upstream-ckan --our-base-uri http://aquarius.tw.rpi.edu/projects/ieeevis --our-source-id tw-rpi-edu --our-datahub-id twc-ieeevis
```

### What is next