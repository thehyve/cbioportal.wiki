Once you have initialized MySQL with the seed database, you are ready to import a sample cancer study.  This is recommended, so that you can verify everything is working.

# Download the Sample Study

To get started, download the sample study:  [brca-example-study.tar.gz](http://cbio.mskcc.org/cancergenomics/public-portal/downloads/brca-example-study.tar.gz).

Then, unpack and move the directory into your root cbio portal development directory.  The directory should be called `portal-study`.

# Import the Sample Study

The steps to import a study are described in [Data Loading](Data-loading).

TODO - remove? 

First set the path to the jar of the JDBC Connector:

    CONNECTOR_JAR=$(echo $CATALINA_HOME/lib/mysql-connector-java-*-bin.jar)

Make sure the ``CONNECTOR_JAR`` variable is pointing to one jar:

    echo $CONNECTOR_JAR
    # output e.g. /Library/Tomcat/lib/mysql-connector-java-5.1.35-bin.jar   

For newest version of cBioPortal code also read


# Important

Please note that these data files are intentionally small, and do not contain all genes or all samples.  Therefore, when you deploy in the next step, and search for, e.g. BRCA1, you may not see any mutations.  If you want to see mutations, try searching for:  ACVR1B.