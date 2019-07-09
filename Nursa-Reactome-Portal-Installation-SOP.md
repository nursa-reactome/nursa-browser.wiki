Introduction
------------
This SOP describes the steps to build and deploy the Nursa Reactome
Portal (a.k.a the SPP Reactome Portal).

*Note*: For illustration purposes, we assume the following environment:

* MySql version 5.7

* Tomcat version 7

* Solr version 7.2.1

* User `me`, group `us`, password `mine`, host `our.org`

* Curation server `curation.our.org`

* CentOS-like Linux deployment server `target.our.org`

* Eclipse IDE on a Mac OS development workstation

* Local GitHub `nursa-reactome` repository location `$HOME/path/to/nursa-reactome`

* Slice database version 55

* Nursa Reactome Portal database version 5

* 04/01/2018 build date

The instructions should be adapted as necessary to match your environment.

*Note*: The Nursa project was renamed to Signaling Pathway Project (SPP)
in late 2018. We use the legacy designation *Nursa* in this guide.

*Note*: The Nursa Portal build process is largely determined by the base
Reactome build process. That process is complicated, idiosyncratic and
changeable. There is no guide like this for the base Reactome product and
no consolidated list of changes to the base Reactome build process. Changes
to the process sometimes result in obscure errors that must be worked through
on a case-by-case basis. These instructions are current as of June 2019.

*Note*: the release server static file locations are subject to change without
notice. If a location is not found, search for it on the server or contact EBI
to get the new location, then update this SOP accordingly.

Build
-----

1. Clone all of the [Nursa Reactome](https://github.com/nursa-reactome)
   GitHub projects.

   The Nursa Reactome repository forks selected
   [Reactome](https://github.com/reactome)
   and [Reactome PWP](https://github.com/reactome-pwp)
   projects and adds Nursa-specific projects.

   Since base Reactome projects usually do not apply git version
   tags and volatile projects occasionally disappear entirely
   during refactoring, every Reactome project which is used
   directly to build the Nursa Reactome Portal is forked
   whether or not it is modified.

   The Nursa Reactome projects are tagged for traceability with
   a `nursa-v`_version_ release when a new Nursa Reactome portal
   is released, where *version* is the Nursa portal release
   version, e.g. `nursa-v5`. (This convention began with the
   fourth Nursa portal release).

2. Review the project README files on GitHub. Instructions
   in the README files forked from the Reactome GithHub repository
   are occasionally incomplete or inaccurate, e.g. the execution
   arguments, but contain useful information.

   _Note_: README instructions which specify running a
   jar file with embedded dependencies,
   e.g. `analysis-core`, can be faulty due to a Maven
   bug. Use an Eclipse run configuration instead as shown,
   e.g., in the [Analysis Core Build](#build-analysis-core)
   and [Graph Importer Build](#build-graph-importer-core)
   steps below.

3. Create local Eclipse projects using the
   `File` -> `Open Projects from File System...` pulldown menu
   item.

4. Add Eclipse `Properties` -> `Project Facets` as necessary.
   All projects have the Java facet. Servlet and Spring projects
   have the `Dynamic Web Module` facet.

5. Configure Maven projects according to the various project
   README directions. Alternatively, define the profiles in the
   [Maven Settings Template](
       https://github.com/nursa-reactome/nursa-browser/wiki/Maven-Settings-Template
   )
   in this wiki. The profiles defined in that template are used
   in the example Maven builds below.
    
   *Note*: the profile properties often change with new releases and
   the project README documentation usually lags the changes.
   See the template for more information.
   
11. Build and install the GSEA jar file as described in the
    `gsea-desktop` project README. This file is a prerequisite
    for the `gsea-service` build in the
    [Build Projects](#build_projects) step.
   
12. Pull the Nursa project changes, if necessary:

        echo "Updating local Nursa repositories from the origin..."
        (cd $HOME/path/to/nursa-reactome; \
         for d in *; do \
             (cd $d; git pull origin master); \
             echo "Updated $d."; \
         done)

13. Refresh the Nursa forks from their source, if necessary.
    This should be done if the source project is at a stable,
    consistent checkpoint of a Reactome release.

    Note that Reactome project `master` branches do not always
    reflect the preferred basis for a Nursa build. Rather,
    master branches sometimes reflect prospective work-in-progress
    changes targeted to a forthcoming release. Furthermore,
    production releases are sometimes made from the  `dev` branch.

    Since Reactome projects do not tag release checkpoints, it is
    recumbent on the Nursa deployer to determine stable, consistent
    Reactome project checkpoints for a target Nursa release. This
    often occurs shortly following a public Reactome release.
    Looking for a commit that updates the Maven project version
    is also a clue. Also, check `dev` branch commits to discern if
    a recent change was released into production. In that case,
    it might be desirable to pull the Reactome `dev` branch into
    the Nursa fork `master`.

    If you are confident that you can refresh the Nursa forks
    from the current Reactome projects, then pull the relevant
    changes as follows:

        echo "Updating local Nursa repositories from upstream..."
        (cd $HOME/path/to/nursa-reactome; \
         for d in *; do \
            (cd $d; \
             remote=`git config -l | \
                     grep -Eo 'remote.reactome(-pwp)?\.url' | \
                     grep -Eo 'reactome(-pwp)?'`; \
             if [ -n "$remote" ]; then \
                 git pull $remote master; \
                 echo "Updated $d."; \
             fi) \
         done)

    The `remote` temp variable is set to `reactome`, `reactome-pwp`
    or an empty string depending on whether the project is forked
    from `reactome`, `reactome-pwp` or is unforked, resp.

14. Change to the `gsea-service` `nursa` branch, then update and
    rebase any changes:
    ````
    cd gsea-service
    git pull origin master
    git pull origin nursa
    git checkout nursa
    git rebase master
    cd ..
    ````

15. Push changes to the origin, if necessary:

        echo "Pushing local changes to the origin..."; \
        (cd $HOME/path/to/nursa-reactome; \
         for d in *; do \
             (cd $d; git push); \
             echo "Pushed $d."; \
         done)

21. <a name="build_projects"></a>
    Open a console on the local repository location and build
    the following projects in reverse dependency order:

        (cd data-content; \
         mvn clean package -U -P development,neo4j,solr,content)
        (cd content-service; \
         mvn clean package -U -P development,neo4j,solr,content,content-service)
        (cd data-content; mvn clean package -U)
        (cd graph-importer; mvn clean package -U)
        (cd InteractorExporter; mvn clean package -U -DskipTests)
        (cd analysis-core; mvn clean install -U)
        (cd analysis-client; mvn clean install -U)
        (cd diagram; mvn clean install -U)
        (cd diagram-converter; mvn clean package -U)
        (cd diagram-js; mvn clean package -U)
        (cd fireworks-layout; mvn clean install -U)
        (cd fireworks; mvn clean install -U)
        (cd fireworks-js; mvn clean package -U)
        (cd search-indexer; mvn clean package -U)
        (cd nursa-model; mvn clean install -U)
        (cd nursa-service; mvn clean package -U -P development,solr,nursa -DskipTests)
        (cd analysis-service; mvn clean package -U -P development,solr,static,mail,analysis-service)
        (cd gsea-model; mvn clean install -U)
        (cd gsea-service; mvn clean package -U -DskipTests)
        (cd widgets; mvn clean install -U)
        (cd browser; mvn clean install -U)
        (cd nursa-browser; mvn clean package -U)

    Local dependency projects are installed to the local
    Maven repository cache in order to pick up Nursa
    modifications. Local services and the browser are
    packaged without install, since they are run locally
    and do not need to be exported to a EBI Maven repository.

    Alternatively, run the builds in Eclipse by creating
    `Run` configurations with the appropriate Maven goals.
    You will eventually find it easier to run most individual
    builds in Eclipse with custom Run configurations.

    Packages can be rebuilt by prepending the Maven `clean` goal.

    For a production deployment, replace the `development` goal
    with `production` above.

    Notes:

    * The `browser` fork is installed locally in order to pick
      up the Nursa-specific changes.

    * As of April 2019, `gsea-model`, `gsea-desktop` and
      `nursa-model` are built and installed in the local
      workstation Maven repository, since there is no shared
      Nursa Reactome repository available as yet.

    * Similarly, `widgets` is designed for common use by
      other Reactome projects, but there is no plan to do so
      in the near future.

    * Base Reactome projects, e.g. `analysis-service`, sometimes
      refer to missing EBI repository artifacts, usually
      snapshots. This base Reactome inconsistency might be
      patched by changing the dependency version to the
      latest version found in the
      [EBI Maven repo](https://www.ebi.ac.uk/Tools/maven/repos/content/groups/ebi-repo).
      If that doesn't work, contact EBI to update the snapshot
      repo.

    * `analysis-service` refers to a project named `analysis-report`
      which as of June 2019 does not exist in the standard base Reactome
      GitHub repositories. `analysis-service` build errors related to
      `analysis-report` cannot be resolved until that is fixed.
      The only work-around is to use an older version of
      `analysis-service` and forego building `analysis-service`.

    * The Nursa Reactome `analysis-core` fork has modifications
      which are conveniences unmerged with the base Reactome
      repository.

    * The `CuratorTool` fork includes slicing configuration files
      tailored for the Nursa Reactome portal.

    * The remaining `reactome` and `reactome-pwp` repositories
      are not forked because they are not modified for the Nursa
      portal and don't have a forked dependency.

    * The `gsea-service` and `nursa-service` `skipTests` option
      prevents unit tests from running. These service tests require
      a running service and will therefore fail since the build does
      not start the service. The tests are enabled by default
      because that simplifies the project.

22. Make and install the custom gsea Maven artifact:
    ```
    (cd $HOME/path/to/nursa-reactome/gsea-desktop;
     mvn clean package -U;
     mvn install:install-file -Dfile=dist/gsea-3.0.jar \
         -DgroupId=edu.mit.broad -DartifactId=gsea \
         -Dversion=3.0 -Dpackaging=jar)
    ```

23. Create a `tomcat7:run` `Run` configuration for the
    [GSEA Service](https://github.com/nursa-reactome/gsea-service)
    and [Nursa Service](https://github.com/nursa-reactome/nursa-service)
    projects, as desribed in the README files.

31. cd to the `nursa-reactome/CuratorTool` repository.

32. <a name="build_slicing_run"></a>
    Create a `CuratorTool` Eclipse Java run configuration with
    main class `org.gk.slicing.SlicingEngine` and VM argument
    `-Xmx8G`.

33. Copy `slicingTool.prop.template` to `slicingTool.prop` and
    modify it to reflect your settings, e.g:
    ````
    dbHost=localhost
    dbUser=me
    dbPwd=mine
    slicingDbHost=localhost
    slicingDbName=nursa_5
    releaseNumber=5
    slicingDbUser=me
    slicingDbPwd=mine
    slicingDbPort=3306
    speciesFileName=nursa_species.txt
    releaseTopicsFileName=nursa_topics.txt
    isInDev=true
    ````

    The version numbers reflect the target release.
    Set the `lastReleaseDate` to the previous `releaseDate` and
    the `releaseDate` to the current date.

41. Install MySQL locally, if necessary, and grant all
    access to your userid, `me` in this example.

42. Open an editor on the `$MYSQL_HOME/my.cnf` configuration
    file and add the following:
    ```
    [mysqld]
    max_allowed_packet=500M
    ````

    This setting is required for the [slicing step](#build-slicing-step).

43. Restart MySQL.

44. The slicing tool hard-codes the mysql executable location
    to `/usr/local/mysql/bin/`. If, as is likely, your
    workstation MySQL location differs, then create a link
    accordingly:

        (cd /usr/local; ln -s $MYSQL_HOME mysql)

45. Install Solr and create the file `$SOLR_HOME/etc/realm.properties`
    with the following content:
    ```
    admin: mine,solr-admin
    reactome: mine,read
    me: mine,solr-admin
    ```

46. Link the Solr configuration to the local `search-indexer` installation:
    ```
    mkdir -p $SOLR_HOME/reactome
    ln -s $HOME/path/to/nursa-reactome/search-indexer/solr-conf \
          $SOLR_HOME/reactome/conf
    ```

    This redirection obviates the need for the search-indexer
    [Updating Solr configuration](https://github.com/nursa-reactome/search-indexer#updating-solr-configuration-files)
    step, which doesn't work on a local workstation build.

61. Edit $HOME/.bashrc and add the following root environment variables:
    ```
    export MYSQL_HOME="/usr/local/opt/mysql"
    export SOLR_HOME="/var/solr/data"
    export SOLR_CONF="/usr/local/solr/server/etc"
    export TOMCAT_DATA=`"/usr/local/tomcat7"
    export REACTOME_HOME="/usr/local/reactomes/Reactome/production"
    ````

    `TOMCAT_DATA` is the tomcat deployment location. For some
    installations, this is the value of the tomcat `CATALINA_BASE`
    variable which can be determined by the following command:

        catalina -h | grep CATALINA_BASE | grep -oE '[^[:blank:]]+$'
    
    Alternatively, consult your tomcat installation documentation.
    Verify that the location has a `webapps` subdirectory.

    `SOLR_HOME` is the Solr cores parent directory, as specified
    by Solr. The other variables are convenience settings used
    in subsequent steps.

    _Note_: the directories might differ in your environment
    depending on how you install the components.

62. Refresh your environment:

        . $HOME/.bashrc

71. <a name="build-staging-step"></a>
    Make a staging directory, `$HOME/nursa_5` for this example.

72. `ssh` into the Reactome curation server and export
    the curation snapshot database:
    ````
    mysqldump --user=me --password=mine gk_central >gk_central.sql
    gzip gk_central.sql
    ````

    Substitute the appropriate curation user and password for
    this database.

73. Transfer the snapshot to your local staging area from a
    workstation console:
    ```
    scp -u me -p mine curation.our.org:gk_central.sql.gz \
        $HOME/nursa_5
    gunzip $HOME/nursa_5/gk_central.sql.gz
    ```

81. Create and import the `gk_central` slicing input MySQL database:
    ```
    mysqladmin --user=me --password=mine create gk_central
    mysql --user=me --password=mine \
          gk_central <$HOME/nursa_5/gk_central.sql
    ```

    *Caution*: Be sure to include the `gk_central` database
    `mysql` argument.

82. Delete the `gk_central` SQL from the staging area, since it
    is no longer used:

        rm $HOME/nursa_5/gk_central.sql

83. Review the Nursa portal Nuclear Receptor Signaling pathway in
    the CuratorTool as follows:

    * Open the CuratorTool
    * Create a new project
    * Synchronize with the local `gk_central` database
    * Open the Database Browser Schema view
    * Select `Pathway`
    * Search for _displayName `Signaling by Nuclear Receptors`
    * Examine the child pathways release status

84. If it is desirable to release the child pathways:
    * Check out the `Signaling by Nuclear Receptors` instance
    * Switch to the main CuratorTool window
    * Select `Pathway`
    * Double-click on `Signaling by Nuclear Receptors` to open the edit property panel
    * Change the _doRelease flag to `false` and answer yes in the propagation pop-up
    * Change the _doRelease flag to `true` and answer yes in the propagation pop-up
    * Select Database > Check In

85. Review the base Reactome pathway topics to determine if any should be added to 
    the `CuratorTool` `nursa_topics.txt`. Only human top-level pathways should be
    added. The base Reactome pathway topics file is located on the release
    server at `/usr/local/gkbdev/slicingTool`. The first `nursa_topics.txt` should
    be `Signaling by Nuclear Receptors`. 

91. Modify `slicingTool/slicingTool.prop` as necessary, e.g.:
    ````
    dbHost=localhost
    dbName=gk_central
    dbUser=me
    dbPwd=mine
    slicingDbName=nursa_5
    releaseTopicsFileName=nursa_topics.txt
    releaseDate=2018-04-01
    lastReleaseDate=2018-01-01
    ````

    _Note_: the last release date is the date of the prior curation
    snapshot. One place to find this is the curation server weekly
    QA slicing configuration file at
    `/usr/local/reactomes/Reactome/production/qa/weekly/SlicingTool/slicingTool.prop`.
    This is important to get right because it determines which curation
    changes are applied.

92. Launch the `CurationTool` [Slicing run](#build_slicing_run)
    configuration in Eclipse.

93. Close the CuratorTool, if necessary.

100. Confirm that the `graph-importer` `pom.xml` `neo4j.version`
     property is the same as your installed Neo4j version.
     If not, then visit the
     [Neo4j Download](https://neo4j.com/download-center/#releases)
     page and install the version that matches at least the
     leading *major.minor* portion of the `graph-importer`
     version.

101. <a name="build-graph-importer-core"></a>
     Make an Eclipse Java run configuration for the
     `graph-importer` `org.reactome.server.graph.Main`
     class with program arguments:
    
         -d nursa_5 -u me -p mine -o target/nursa.graphdb.v5
 
     *Note*: If a NPE error is thrown, then ensure that the
     CuratorTool is closed and rerun.

102. Run this `graph-importer` Eclipse run configuration.

103. Copy the new database to the standard Reactome graph
     database location:
     ````
     mkdir -p $REACTOME_HOME/GraphDB
     cp -R target/nursa.graphdb.v5 $REACTOME_HOME/GraphDB
     ````

104. Redirect the the Neo4j graph database to the standard
     Reactome graph database location:
     ```
     (cd $REACTOME_HOME/GraphDB; \
      rm -f nursa.graphdb; ln -s nursa.graphdb.v5 nursa.graphdb)
      rm -f graph.db; ln -s nursa.graphdb graph.db)
     (cd $NEO4J_HOME/data/databases/; \
      rm -f graph.db; ln -s $REACTOME_HOME/GraphDB/graph.db)
     ```

111. Make an Eclipse Java run configuration for the
     `diagram-converter` `org.reactome.server.diagram.converter.Main`
     class with program arguments:
    
         -d mine -f nursa_5 -g me -h mine -o target
 
112. Run this `diagram-converter` Eclipse run configuration.

113. Move the `diagram-converter` output to the install location:

         mv $HOME/path/to/nursa-reactome/diagram-converter/target/* \ 
            $REACTOME_HOME/Website/static/download/55/diagrams

121. Make an Eclipse Java run configuration for the
     `fireworks-layout` `org.reactome.server.fireworks.Main`
     class with program arguments:
    
         -k mine -s Homo_sapiens -f config -o output -v
    
     and VM arguments `-Xmx8G`.

122. Run the `fireworks-layout` Eclipse run configuration.

123. Move the `fireworks-layout` output to the install location:

         mv output $REACTOME_HOME/Website/static/download/55/fireworks

124. Copy the existing interactors database from the release server:
     ```
     scp release.our.org:/usr/local/reactomes/Reactome/production/ContentService/interactors.db \
         $HOME/nursa_5/interactors_v55.db
     (cd $REACTOME_HOME/ContentService; \
      cp $HOME/nursa_5/interactors_v55.db .; \
      rm interactors.db; ln -s interactors_v55.db interactors.db)
     ```

125. Make an Eclipse Java run configuration for the
     `InteractorsExporter` `org.reactome.server.tools.interactor.exporter.Main`
     class with program arguments:
    
         -h localhost -b 7474 -u neo4j -p mine -o target

126. Run the `InteractorsExporter` Eclipse run configuration.

127. Move the `InteractorsExporter` output to the install location:
     ```
     mkdir $REACTOME_HOME/Website/static/download/55/interactors
     mv target/reactome.*.interactions.* \
        $REACTOME_HOME/Website/static/download/55/interactors
     ```

141. <a name="build-analysis-core"></a>
     Copy the existing analysis database from the release server:
     ```
     scp release.our.org:/usr/local/reactomes/Reactome/production/AnalysisService/input/analysis_v55.bin \
         $HOME/nursa_5
     (cd /usr/local/reactomes/Reactome/production/AnalysisService/input; \
      cp $HOME/nursa_5/analysis_v55.bin .;
      rm analysis.bin;
      ln -s analysis_v55.bin analysis.bin)
     ```

     Copy the existing analysis intermediate file rather than following
     the `analysis-core` project README in order to work around various
     problems, e.g. a Maven single-jar generator bug. The standard
     Reactome analysis database is sufficient for the Nursa portal.

142. ssh into the release server and bundle the EHLD files:
     ```
     ssh release.our.org
     tar czf static.tar.gz \
         -C /usr/local/reactomes/Reactome/production/Website/static/download/55 \
         ehld
     exit
     ```

143. Copy the release server EHLD files to your workstation:
     ```
     scp release.our.org:ehld.tar.gz $HOME/nursa_5
     tar xf $HOME/nursa_5/ehld.tar.gz -C $REACTOME_HOME/Website/static/download/55
     ```

161. Download and unzip the Reactome release `ReactomePathways.gmt` file:
     ```
     scp release.our.org:/usr/local/reactomes/Reactome/production/Website/static/download/55/ReactomePathways.gmt.zip \
         $HOME/nursa_5
     (cd $HOME/nursa_5; unzip ReactomePathways.gmt.zip && rm ReactomePathways.gmt.zip)
     ```

162. Verify that the file does not have duplicate pathways:

         cut -f 1,1 $HOME/nursa_5/ReactomePathways.gmt | sort -f | uniq -ci | \
            grep '^[[:space:]]*[2-9]'

     This command returns a list of the redundant pathways preceded by the
     occurrence count. Note that pathway names are case-insensitive. Correct
     the file as necessary to remove duplicates. Duplicate pathways are
     reported as an error in GSEA analysis. Notify EBI if duplicates occur.

163. Copy the `.gmt` file to the GSEA and Nursa service projects:
     ```
     cp $HOME/nursa_5/ReactomePathways.gmt \
        $HOME/path/to/nursa-reactome/gsea-service/src/main/resources/ReactomePathways_human_55.gmt
     cp $HOME/nursa_5/ReactomePathways.gmt \
        $HOME/path/to/nursa-reactome/nursa-service/src/main/resources/ReactomePathways_human_55.gmt
     ```

     Delete any outdated `.gmt` files.

164. Open the Eclipse `gsea-service` and `nursa-service` project
     `src/main/resources/application.properties` file and update the `gmtResource`
     property, e.g.:
     ```
     gmtResource=ReactomePathways_human_55.gmt
     ```

     The file is copied by the build to `target/WEB-INF/classes` and thus
     found on the classpath.

165. Rebuild the GSEA service project:
     ```
     (cd $HOME/path/to/nursa-reactome/gsea-service; mvn package -DskipTests=true)
     ```

171. Modify the Eclipse `gsea-service` project `src/main/resources/application.properties`
     `gmtResource` setting to point to the new `.gmt` file:

          gmtResource = ReactomePathways_human_55.gmt

201. Make an Eclipse Java run configuration on the `search-indexer`
     `org.reactome.server.tools.indexer.Main` class with arguments:

         -d mine -g mine -i smtp.our.org -k me@our.org \
         -h $REACTOME_HOME/ContentService/interactors.db

     This configuration runs the indexer directly rather than using the
     `setup-solr.sh` script, which does not support a local workstation environment.

202. Set the Eclipse Preferences Run/Debug Console buffer size to a reasonable
     size, say 100,000, since the `search-indexer` execution will unintentionally
     eat up the buffer with a status that doesn't run as expected in an Eclipse
     console window.

203. Launch the Eclipse `search-indexer` run configuration to build the index.

204. Populate the Solr `nursa` index as described in the `nursa-indexer` README.

205. <a name="verify-step"></a>
     Verify the application.

206. Commit and push the `nursa-reactome` `gsea-service` changes:
     ````
     cd gsea-service
     git checkout nursa
     git add src/main/resources
     git commit --message Update the Nursa portal .gmt file.
     git push origin nursa
     ````
     *Caution*: Only push these changes into the `nursa` branch.
     Do not push these changes into the  `master` branch.
     ReactomeFIVIZ uses the GSEA service `master` branch and it
     has been deemed preferable to set the property in the
     `master` branch to whatever ReactomeFIVIZ uses.

207. If changes were made to other projects, then commit the changes and push
     them to the respective GitHub repositories. Check that all changes have
     been pushed as follows:
     ````
     cd $HOME/path/to/nursa-reactome
     for d in *; \
       do echo $d:; (cd $d; git status | grep master); echo ""; \
     done
     ````
     All committed but unpushed project changes can be pushed as follows:
     ````
     cd $HOME/path/to/nursa-reactome
     for d in *; \
       do echo $d:; \
          (cd $d; git status | grep -q 'branch is ahead' && git push); \
         echo ""; \
     done
     ````

211. <a name="bundle-release-steps"></a>
     cd to the workstation staging directory `$HOME/nursa_5`.

212. Bundle the Solr files:
     ```
     tar czf solr-conf.tar.gz -LC $SOLR_CONF \
         jetty.xml realm.properties webdefault.xml
     tar czf solr-data.tar.gz -LC $SOLR_HOME nursa reactome
     ```

     The `-L` option follows symbolic links. The Linux
     version of this option is `-h`.

213. Copy the webapps to the staging area, excluding the
     base Reactome product browser:
     ```
     cp $HOME/path/to/nursa-reactome/analysis-service/target/AnalysisService.war .
     cp $HOME/path/to/nursa-reactome/content-service/target/ContentService.war .
     cp $HOME/path/to/data-content/content-service/target/content.war .
     cp $HOME/path/to/nursa-reactome/gsea-service/target/GseaService.war .
     cp $HOME/path/to/nursa-reactome/nursa-browser/target/NursaBrowser.war .
     cp $HOME/path/to/nursa-reactome/nursa-service/target/NursaService.war .
     cp `ls $HOME/path/to/nursa-reactome/fireworks-js/target/fireworks*.war | tail -1` \
        FireworksJs.war
     cp `ls $HOME/path/to/nursa-reactome/diagram-js/target/diagram*.war | tail -1` \
        DiagramJs.war
     ```
     The last two commands copy the latest version of the target `.war` file
     and rename it.

214. Bundle the Neo4j graph database:

         tar czf nursa.graphdb.v5.tar.gz -C $REACTOME_HOME/GraphDB nursa.graphdb.v5

215. Bundle the static web site files:
     
         (cd $REACTOME_HOME/Website/static/download/55; \
          tar czf $HOME/nursa_5/static.tar.gz *)

216. Bundle the dataset cache:
     
         tar czf datasets.tar.gz -C $REACTOME_HOME/nursa datasets

217. Archive the staging bundle for posterity:

         tar czf $HOME/path/to/backups/nursa-v5.tar.gz -C $HOME nursa_5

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

       scp $HOME/Downloads/jdk-8u161-linux-x64.rpm me@target.our.org:

5. On the server, install the rpm:

       sudo yum --nogpgcheck localinstall $HOME/jdk-8u161-linux-x64.rpm

6. Add the following line to `$HOME/.bashrc`:

       export JAVA_HOME=/usr/java/default

7. Refresh your environment:

       . $HOME/.bashrc

8. Install MySQL and tomcat:

       yum install yum mysql55-server mysql55 tomcat7

10. Start MySQL:

        sudo service mysqld start

11. Follow the directions printed to the console to change the root password:

        /usr/libexec/mysql55/mysqladmin -u root password 'mine'

12. Make a non-root MySQL user:
    ```
    mysql --user=root --password=mine
    mysql> CREATE USER 'me'@'localhost' IDENTIFIED BY 'mine';
    mysql> GRANT ALL PRIVILEGES ON *.* TO 'me'@'localhost' IDENTIFIED BY 'mine' WITH GRANT OPTION;
    ```
    Don't grant access to a host other than `localhost`.

21. Install Neo4j per the
    [Yum KnowledgeBase Article](https://neo4j.com/developer/kb/how-to-list-and-install-neo4j-versions-using-yum/).
    Modify the instructions to use sudo.

22. Start Neo4j:

        sudo service neo4j start

23. Change the Neo4j password:

        curl -H "Content-Type: application/json" \
             -X POST -d '{"password":"mine"}' \
             -u neo4j:neo4j http://localhost:7474/user/neo4j/password

24. Install Solr:

        wget https://raw.githubusercontent.com/reactome/search-indexer/master/setup-solr.sh
        ./setup-solr.sh -a -m mine -n 7.2.1

25. Make the Reactome directories:
    ```
    sudo chmod a+w /usr/local
    sudo -u tomcat mkdir -p /usr/local/reactomes/Reactome/production/Website/static/download/55
    sudo -u tomcat mkdir /usr/local/reactomes/Reactome/production/GraphDB
    sudo -u tomcat mkdir -p /usr/local/reactomes/Reactome/production/ContentService/custom
    sudo -u tomcat mkdir /usr/local/reactomes/Reactome/production/ContentService/export
    ```

27. Edit $HOME/.bashrc and add the following root environment variables:
    ```
    export NEO4J_HOME="/var/lib/neo4j"
    export SOLR_HOME="/var/solr/data"
    export SOLR_CONF="/opt/solr/server/etc"
    export TOMCAT_DATA='/var/lib/tomcat7'
    export REACTOME_HOME="/usr/local/reactomes/Reactome/production"
    ```

28. Refresh your environment:

        . $HOME/.bashrc

31. <a name="deploy-transfer-step"></a>
    Make a transfer staging directory on the server:
    ```
    mkdir nursa_5
    cd nursa_5
    ```

32. Copy the Build [release bundle](#bundle-release-steps)
    files from your workstation to the server in your
    workstation console:
    ```
    scp $HOME/nursa_5/*.* me@target.our.org:nursa_5
    ```

34. Stop the services in the server console:
    ```
    sudo service tomcat7 stop
    sudo service neo4j stop
    sudo service solr stop
    ```

35. Extract the files:
    ```
    sudo -u neo4j tar xf nursa.graphdb.v5.tar.gz -C $REACTOME_HOME/GraphDB
    sudo -u solr tar xf solr-conf.tar.gz -C $SOLR_CONF
    sudo -u solr tar xf solr-data.tar.gz -C $SOLR_DATA
    sudo -u tomcat cp `ls *.war | grep -v NursaBrowser` \
                      $TOMCAT_DATA/webapps
    sudo -u tomcat cp NursaBrowser.war $TOMCAT_DATA/webapps/ROOT.war
    sudo -u tomcat mkdir -p $REACTOME_HOME/nursa
    sudo -u tomcat tar xf datasets.tar.gz -C $REACTOME_HOME/nursa
    sudo -u tomcat mkdir -p $REACTOME_HOME/Website/static/download/55
    sudo -u tomcat tar xf static.tar.gz \
                       -C $REACTOME_HOME/Website/static/download/55
    sudo -u tomcat cp interactors_v55.db $REACTOME_HOME/ContentService
    sudo -u tomcat mkdir -p /usr/local/gkb/GKB/scripts/release/WebELVTool
    sudo -u tomcat cp ReactomePathways.gmt \
                      /usr/local/gkb/GKB/scripts/release/WebELVTool
    sudo -u tomcat cp analysis_v55.bin $REACTOME_HOME/AnalysisService/input
    ```

    *Note*: **the `NursaService` webapp must be renamed to `ROOT`**.

40. Enable the Reactome graph database:
    ```
    (cd $REACTOME_HOME/GraphDB; \
     sudo -u neo4j rm -f graph.db; \
     sudo -u neo4j ln -s nursa.graphdb.v5 graph.db)
    ```

41. Enable the interactors:
    ```
    (cd $REACTOME_HOME/ContentServices;
     sudo -u tomcat rm interactors.db; 
     sudo -u tomcat ln -s interactors_v55.db interactors.db)
    ````

42. Enable the Reactome static content:
    ```
    (cd $REACTOME_HOME/Website/static/download; \
     sudo -u tomcat rm -f current; \
     sudo -u tomcat ln -s 55 current)
    ```

43. Enable the analysis file:
    ```
    (cd $REACTOME_HOME/AnalysisService/input; \
     sudo -u tomcat rm analysis.bin; \
     sudo -u tomcat ln -s analysis_v55.bin analysis.bin)
    ```

44. Enable the Neo4j database:
    ```
    (cd $REACTOME_HOME/GraphDB; \
     sudo chown -R neo4j:neo4j .; \
     sudo -u tomcat ln -s nursa.graphdb.v5 nursa.graphdb; \
     sudo -u tomcat ln -s nursa.graphdb graph.db)
    (cd $NEO4J_HOME/data/databases; \
     [ -e graph.db ] || sudo -u neo4j ln -s $REACTOME_HOME/GraphDB/graph.db)
    ```

45. Check the Neo4j, tomcat and Solr versions and update them if
    necessary. For example, run `neo4j version` to see the current version
    and `sudo yum update neo4j` to update the version.

46. If there has been a change to the NursaService dataset response format,
    then clear the dataset cache:

        sudo -u tomcat rm -r $REACTOME_HOME/nursa/dataset/*

47. Restart the services:
    ```
    sudo service neo4j start
    sudo service solr start
    sudo service tomcat7 start
    ```

50. Once the release is verified, double-check that pending
    changes have been committed and pushed as described in
    the [verify](#verify-step) step. cd in a workstation
    console to each local `nursa-reactome` project, commit
    any pending changes on the master branch, tag the source
    as `nursa-v5` (`git tag nursa-v5`) and update the
    GitHub repository (`git push; git push --tags`). If,
    and only if, you are confident that all projects are
    committed and ready to be tagged, then you can do this
    in one command as follows:
    ```
    for d in $HOME/path/to/nursa-reactome/*; \
    do (cd $d; git tag nursa-v5; git push; git push --tags); \
    done
    ```

Redeployment
------------
Update a previously deployed target AWS instance by starting
with the Build [staging step](#build-staging-step) and the
Deploy [transfer step](#deploy-transfer-step).
