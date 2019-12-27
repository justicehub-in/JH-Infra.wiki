### Reference Documentation

* [Install CKAN from source](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html)
* [Install and use Solr 6.5 with CKAN](https://github.com/ckan/ckan/wiki/Install-and-use-Solr-6.5-with-CKAN)
* [CKAN Datastore Extension](https://docs.ckan.org/en/2.8/maintaining/datastore.html)
* [CKAN: Creating a sysadmin user](https://docs.ckan.org/en/2.8/maintaining/getting-started.html#create-admin-user)

### Ref Threads on SO

* [solr on ubuntu 18.04 with ckan 2.8.2](https://github.com/ckan/ckan/issues/4916)
* [Source install docs for Ubuntu 18.04 don't work with solr-jetty](https://github.com/ckan/ckan/issues/4762)
* [Is it possible to install ckan on ubuntu 18.04?](https://github.com/ckan/ckan/issues/4311)
* [How do I change the number of open files limit in Linux?](https://stackoverflow.com/questions/34588/how-do-i-change-the-number-of-open-files-limit-in-linux/)
* [How do I increase the open files limit for a non-root user?](https://askubuntu.com/questions/162229/how-do-i-increase-the-open-files-limit-for-a-non-root-user)
* [Solr Error This Indexschema is not mutable](https://stackoverflow.com/questions/31719955/solr-error-this-indexschema-is-not-mutable)

### Configuration

* Ubuntu 18.04
* Python 2.7

### Setup Process

    screen -S ckan
    sudo su ubuntu

* [Install the required packages](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#install-the-required-packages)

* [Install CKAN into a Python virtual environment](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#install-ckan-into-a-python-virtual-environment)

        NOTE: virtualenv-name : ckan-env
        NOTE: use the stable ckan version and not the development version for pip install ckan

* [Setup a PostgreSQL database](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#setup-a-postgresql-database)

        NOTE: change the db user and db name

* [Create a CKAN config file](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#create-a-ckan-config-file)

* Setup Solr

    * Docs: https://github.com/ckan/ckan/wiki/Install-and-use-Solr-6.5-with-CKAN
    * Download the source and extract:

            wget http://apachemirror.wuchna.com/lucene/solr/8.3.1/solr-8.3.1.zip
            unzip solr-8.3.1.zip
    * Install using the shell script

            cd solr-8.3.1/bin/
            sudo ./install_solr_service.sh ../../solr-8.3.1.zip
    * Create the `ckan` core

            sudo su solr
            cd /opt/solr/bin
            ./solr create -c ckan
    * Proceed to edit the configuration files.

            cd /var/solr/data/ckan/conf
    * Open solrconfig.xml and insert following line into the root `<config>` element:

            <schemaFactory class="ClassicIndexSchemaFactory"/>
    * Comment the element `add-schema-fields` from `<updateRequestProcessorChain`'s `processor` attribute.
    * Next, remove the `managed-schema` file
    * and symlink the schema.xml from CKAN:

            ln -s /usr/lib/ckan/default/src/ckan/ckan/config/solr/schema.xml schema.xml
    * Restart solr:

            sudo service solr restart
    * Finally, change the solr_url setting in your CKAN configuration file (/etc/ckan/default/development.ini) to point to your Solr server, for example:

            solr_url=http://<server_ip>:8983/solr

* [Link to who.ini](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#link-to-who-ini)
* [Create database tables](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#create-database-tables)
* [Set up the DataStore](https://docs.ckan.org/en/2.8/maintaining/datastore.html#setting-up-the-datastore)

        NOTE: rename the db for datastore
        NOTE: We have not yet set DataPusher
* [You’re done!](https://docs.ckan.org/en/2.8/maintaining/installing/install-from-source.html#you-re-done)
* [Deploy a source install](https://docs.ckan.org/en/2.8/maintaining/installing/deployment.html)