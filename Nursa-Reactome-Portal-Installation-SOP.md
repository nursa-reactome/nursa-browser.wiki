Introduction
------------
This SOP describes the steps to build and deploy the Nursa Reactome Portal.

Note: For illustration purposes, we assume the following environment:

* MySql version 5.5

* Tomcat version 8

* Solr version 7.2.1

* User `me`, group `us` and password `mine`

* Eclipse IDE on a Mac OS development workstation

* CentOS-like Linux deployment server

* 04/01/2018 build date

The instructions should be adapted as necessary to match your
environment.

Build
-----

1. Clone all of the [Nursa Reactome](https://github.com/nursa-reactome)
   GitHub projects. The Nursa Reactome repositiory forks
   selected [Reactome](https://github.com/reactome)
   and [Reactome PWP](https://github.com/reactome-pwp)
   projects and adds Nursa-specific projects.

   Since base Reactome projects usually do not apply git version
   tags and volatile projects occasionally disappear entirely
   during refactoring, every Reactome project which is used
   directly to build the Nursa Reactome Portal is forked
   whether or not it is modified.

   The Nursa Reactome projects are tagged with a `nursa-`_date_
   release when a new Nursa Reactome portal is released.

2. Review the project README files on GitHub. Instructions
   forked from the Reactome GithHub repository could be
   incomplete or inaccurate, but contain useful information.

3. Create local Eclipse projects using the
   `File` -> `Open Projects from File System...` pulldown menu
   item.

4. Add Eclipse `Properties` -> `Project Facets` as necessary.
   Servlet and Spring projects are `Dynamic Web Module` facet.

5. Configure the Maven project according to the various
   project README directions. Alternatively, define the
   profiles in the [Maven Settings Template](
       https://github.com/nursa-reactome/browser/wiki/Maven-Settings-Template
   )
   in this wiki. The profiles defined in that template are used
   in the example Maven builds below.

11. Build and install the GSEA jar file as described in the
    `gsea-desktop` project README. This file is a prerequisite
    for the `gsea-server` build in the next step.

12. Open a console on the local repository location and build
    the projects in reverse dependency order:

        (cd interactors-core; mvn clean package -U -DskipTests)
        (cd data-content; mvn clean package -U -P development,neo4j,solr,content)
        (cd content-service; \
         mvn clean package -U -P development,neo4j,solr,content,content-service)
        (cd graph-importer; mvn clean package -U)
        (cd search-indexer; mvn clean package -U)
        (cd nursa-model; mvn clean install -U)
        (cd nursa-service; mvn clean package -U -P development,solr,nursa)
        (cd AnalysisTools/Core; mvn clean install -U)
        (cd AnalysisTools/Service; mvn clean package -U -P analysis-service)
        (cd gsea-model; mvn clean install -U)
        (cd gsea-service; mvn clean package -U -P gsea)
        (cd widgets; mvn clean install -U)
        (cd browser; mvn clean package -U)

    Alternatively, run the builds in Eclipse by creating
    `Run` configurations with the appropriate Maven goals.
    You will eventually find it easier to run most individual
    builds in Eclipse with custom Run configurations.

    Packages can be rebuilt by prepending the Maven `clean` goal.

    The server deployment substitutes the `production` goal for
    the `development` goal above.

    Notes:

    * For now, `gsea-model`, `gsea-desktop` and
      `nursa-model` are built and installed in the local
      workstation Maven repository, since there is no shared
      Nursa Reactome repository available as yet.

    * Similarly, `widgets` is designed for common use by
      other Reactome projects, but there is no plan to do so
      in the near future.

    * `AnalysisTools/Core` is installed locally because the
      Nursa Reactome modifications are conveniences that are
      not merged with the base Reactome repository.

    * `interactors-core` need not be installed because there
      are no Nursa Reactome modifications.

    * The remaining projects are not installed because they
      are not used by other projects.

    * The `interactors-core` tests are skipped per the project
      README.

    * `gsea-service` runs unit tests but not integration tests
      by default as described in the project README.

    * `nursa-service` skips integration tests by default as
      described in the project README.

13. Create a `spring-boot:run` `Run` configuration for the
    [GSEA Service](https://github.com/nursa-reactome/gsea-service)
    and [Nursa Service](https://github.com/nursa-reactome/nursa-service)
    projects, as desribed in the README files.

14. <a name="static_content_links"></a>
    Prepare the Reactome home directory:

        (cd /usr/local; ln -s reactomes/Reactome/production reactome)
        (cd /usr/local/reactome; \
         mkdir -p download/current/fireworks; \
         mkdir -p download/current/diagram; \
         ln -s download/current/fireworks; \
         ln -s download/current/diagram)

    `/usr/local/reactome` can be reset to point to different
    locations for development flexibility.

    The standard Reactome static content location tends to
    change across releases, so the `fireworks` and `diagram`
    symbolic links define a stable location for Maven profiles
    to generate Reactome project properties files.

15. Edit ~/.bashrc and add the following root environment variables:

        export SOLR_HOME="/var/solr/data"
        export SOLR_CONF="/usr/local/solr/server/etc"
        export TOMCAT_HOME="/usr/share/tomcat8"
        export REACTOME_HOME="/usr/local/reactome"
        export NEO4J_DATA="$REACTOME_HOME/GraphDB"

    `SOLR_HOME` is the Solr cores parent directory, as specified
    by Solr. The other variables are convenience settings used
    in subsequent steps.

16. Refresh your environment:

        . ~/.bashrc

17. Make a staging directory, `$HOME/nursa_040118` for
    this example.

21. Obtain the curation snapshot MySQL database import file
    from Guanming and place it in the staging area as
    `$HOME/nursa_040118/nursa_040118.sql`

22. Install MySQL locally, if necessary, and grant all
    access to your userid, `me` in this example.

23. Create the MySQL database:

        mysql --user=me --password==mine
        > CREATE DATABASE nursa_040118;
        > exit;

24. Import the MySQL database:

        mysql --user=me --password=mine nursa_040118 <nursa_040118.sql

    Be sure to include the `nursa_040118` database argument.

31. Open a console on the `graph-importer` project and
    build the graph database:

        ./setup-graph.sh -j -t nursa_040118 -u me -p mine \
                         -d target -e nursa_040118.graphdb

32. Copy the new database to the standard Reactome graph
    database location:

        mkdir -p $NEO4J_DATA
        cp target/nursa_040118.graphdb $NEO4J_DATA

33. Redirect the the Neo4j graph database to the standard
    Reactome graph database location:

        (cd $NEO4J_DATA; \
         ln -s nursa_040118.graphdb nursa.graphdb)
         ln -s graph.db nursa.graphdb)
        (cd $NEO4J_HOME/data/databases/; \
         rm -f graph.db; ln -s $NEO4J_DATA/graph.db)

41. Populate the Solr `nursa` index as described in
    the `nursa-indexer` README.

81. <a name="bundle-release-steps"></a>
    Bundle the Solr files:

        tar czf solr-conf.tar.gz -LC $SOLR_CONF \
            jetty.xml realm.properties webdefault.xml
        tar czf solr-data.tar.gz -LC $SOLR_HOME nursa reactome

    The `-L` option follows symbolic links. The Linux
    version of this option is `-h`.

82. Bundle the webapps:
    ```
    (cd $TOMCAT_HOME/webapps; ls \*.war) | \
    xargs tar czf webapps.tar.gz -C $TOMCAT_HOME/webapps
    ```

83. Bundle the Neo4j graph database:

        tar czf graphdb.tar.gz -C $NEO4J_DATA nursa_040118.graphdb

84. Bundle the remaining Reactome files:

        tar czf static.tar.gz -C $REACTOME_HOME \
            ContentService/interactors.db \
            download/nursa_040118 \
            AnalysisService/input/analysis.bin \
            GKB/scripts/release/WebELVTool/ReactomePathways.gmt \
            nursa

Deploy
------
1. Open a console on your workstation `$HOME` directory.

2. Open another console and `ssh` to the target Linux server.

3. On your workstation, open the browser to the Oracle Java 8
   [download site](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
   and download the Oracle Java 8 Linux x64 JDK rpm (not the JRE).
   There are yum-based instructions in the wild, but those are
   often faulty. In the following steps, we assume the download
   is `jdk-8u161-linux-x64.rpm`. Your release build modifier,
   `8u161` in the example, might differ.

4. Copy the rpm to the target Linux server:

       scp -i ~/.ssh/nursa-reactome-ec2.pem ~/Downloads/jdk-8u161-linux-x64.rpm \
           me@my.compute.amazonaws.com:

5. On the server, install the rpm:

       sudo yum --nogpgcheck localinstall ~/jdk-8u161-linux-x64.rpm

6. Add the following line to `~/.bashrc`:

       export JAVA_HOME=/usr/java/default

7. Refresh your environment:

       . ~/.bashrc

8. Install MySQL and tomcat:

       yum install yum mysql55-server mysql55 tomcat8

10. Start MySQL:

        sudo service mysqld start

11. Follow the directions printed to the console to change the root password:

        /usr/libexec/mysql55/mysqladmin -u root password 'mine'

12. Make a non-root MySQL user:

        mysql --user=root --password=mine
        mysql> CREATE USER 'me'@'localhost' IDENTIFIED BY 'mine';
        mysql> GRANT ALL PRIVILEGES ON *.* TO 'me'@'localhost' IDENTIFIED BY 'mine' WITH GRANT OPTION;

   Don't grant access to a host other than `localhost`.

21. Install Neo4j per the
    [Yum KnowledgeBase Article](https://neo4j.com/developer/kb/how-to-list-and-install-neo4j-versions-using-yum/).
    Modify the instructions to use sudo.

22. Start Neo4j:

        sudo service neo4j start

23. Change the Neo4j password:

        curl -H "Content-Type: application/json" -X POST -d '{"password":"mine"}'\
             -u neo4j:neo4j http://localhost:7474/user/neo4j/password

24. Install Solr:

        wget https://raw.githubusercontent.com/reactome/search-indexer/master/setup-solr.sh
        ./setup-solr.sh -a -m mine -n 7.2.1

25. Make the Reactome directories:

        sudo chmod a+w /usr/local
        mkdir -p /usr/local/reactomes/Reactome/production/GraphDB
        sudo chown me:us /Users/reactome

26. For consistency and flexibility, consolidate the Reactome locations
    in `usr/local/reactome`:

        (cd /usr/local; ln -s reactomes/Reactome/production reactome)
        (cd /Users/reactome; ln -s /usr/local/reactome Reactome)

27. Edit ~/.bashrc and add the following root environment variables:

        export NEO4J_HOME="/var/lib/neo4j"
        export SOLR_HOME="/var/solr/data"
        export SOLR_CONF="/opt/solr/server/etc"
        export TOMCAT_HOME="/usr/share/tomcat8"
        export REACTOME_HOME="/usr/local/reactome"
        export NEO4J_DATA="$REACTOME_HOME/GraphDB"

28. Refresh your environment:

        . ~/.bashrc

31. Make a transfer staging directory on the server:

        mkdir nursa_040118
        cd nursa_040118

32. Copy the Build [release bundle](#bundle-release-steps)
    tar files from your workstation to the server in your
    workstation console:
    ```
    scp -i ~/.ssh/nursa-reactome-ec2.pem ~/nursa_040118/*.tar.gz \
            me@my.compute.amazonaws.com:nursa_040118
    ```

34. Stop the services:

        sudo service tomcat8 stop
        sudo service neo4j stop
        sudo service solr stop

35. Extract the files:

        sudo -u neo4j tar xf graphdb.tar.gz -C $NEO4J_DATA
        sudo -u solr tar xf solr-conf.tar.gz -C $SOLR_CONF
        sudo -u solr tar xf solr-data.tar.gz -C $SOLR_HOME
        sudo -u tomcat tar xf webapps.tar.gz -C $TOMCAT_HOME/webapps
        tar xf static.tar.gz -C $REACTOME_HOME

36. Enable the Reactome static content:

        (cd $REACTOME_HOME/download; \
         ln -s nursa_040118 nursa; \
         ln -s current nursa)
        sudo chown -R tomcat:tomcat $REACTOME_HOME/*
        (cd $REACTOME_HOME; \
         ln -s download/current/fireworks; \
         ln -s download/current/diagram)

    The static content links are described in the Build
    [Reactome home step](#static_content_links).

37. Enable the Neo4j database:

        (cd $NEO4J_DATA; \
         sudo chown -R neo4j:neo4j .; \
         ln -s nursa_040118.graphdb nursa.graphdb; \
         ln -s nursa.graphdb graph.db)
        (cd $NEO4J_HOME/data/databases; \
         sudo -u neo4j ln -s $NEO4J_DATA/graph.db)

8. Restart the services:

        sudo service neo4j start
        sudo service solr start
        sudo service tomcat8 start
