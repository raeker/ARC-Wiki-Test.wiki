# Advanced Research Computing : Admin Service Catalog 

## flux-admin01.arc-ts.umich.edu
#### Non Standard Services that should be up and running

  - **mlx4\_vnic\_confd** *daemon is used to manage host administrated
    VNICs*
  - **openibd**

## flux-admin02.arc-ts.umich.edu

#### Adaptive development environment

  - **pbs\_server**
  - **Moab**
  - **MAM**
  - **MWS**
  - **postgres**
  - **mongodb**

## flux-admin03.arc-ts.umich.edu

## flux-admin04.arc-ts.umich.edu

#### ICINGA2 monitoring

  - **isingaweb2**
  - **apache**
  - **mysql**

## flux-admin05.arc-ts.umich.edu

#### Aliases

  - **redis.arc-ts.umich.edu**

#### Non Standard Services that should be up and running

  - **redis** *Runs the Redis message broker service*
  - **docker** (docker-io) *restarting this service will also restart
    the docker containers*

#### Non Standard Packages installed

  - **redis-2.4.10-1.el6.x86\_64**
  - **upstart-0.6.5-13.el6\_5.3.x86\_64**
  - **docker-io-1.6.2-3.el6.x86\_64**

#### Path/Files dependencies

  - **/etc/init/**
      - **elasticsearch.conf** *upstart script to start the docker
        container running Elasticsearch. File is not owned by any
        package.*
  - **/var/log/elasticsearch/** *Log directory for Elasticsearch, owner
    and group should be set to uid=491(elasticsearch)
    group=491(elasticsearch). Directory is not owned by any package.*
  - **/etc/elasticsearch/** *Directory is not owned by any package.*
      - **elasticsearch.yml** *Elasticsearch config file, mounted into
        the Elasticsearch docker container. File is not owned by any
        package.*
  - **/data1** *Elasticsearch DB directory, since FA08 is only a
    front-end for the ES cluster there is not a DB stored here*
  - **/mnt/systems/es\_backup** *arcts.value.storage.umich.edu:/arcts
    volume currently being used for ES backup*

## flux-admin06.arc-ts.umich.edu

#### Aliases

  - **graphite.arc-ts.umich.edu**
  - **grafana.arc-ts.umich.edu**

#### Non Standard Services that should be up and running

  - **docker** (docker-io) *restarting this service will also restart
    the docker containers*

#### Non Standard Packages installed

  - **upstart-0.6.5-13.el6\_5.3.x86\_64**
  - **docker-io-1.6.2-3.el6.x86\_64**

#### Path/Files dependencies

  - **/etc/init/**
      - **grafana-graphite** *upstart script to start the docker
        container running Graphite+Grafana+Nginx. File is not owned by
        any package.*
      - **elasticsearch.conf** *upstart script to start the docker
        container running Elasticsearch. File is not owned by any
        package.*
  - **/etc/nginx/** *Directory is not owned by any package.*
      - **nginx.conf** *Nginx config file, mounted into the
        Graphite+Grafana+Nginx docker container. File is not owned by
        any package.*
  - **/etc/pki/tls/certs/** *Mounted into the Graphite+Grafana+Nginx
    docker container. Feles below are not owned by any package.*
      - **grafana.arc-ts.umich.edu.fullChain.crt** *InCommon signed cert
        for Grafana bundled with the Incommon CA chain*
      - **grafana.arc-ts.umich.edu.key** *Private key for Elasticsearch
        cert*
      - **graphite.arc-ts.umich.edu.fullChain.crt** InCommon signed cert
        for Graphite bundled with the Incommon CA chain\*
      - **graphite.arc-ts.umich.edu.key** *Private key for Kibana cert*
  - **/var/log/elasticsearch/** *Log directory for Elasticsearch, owner
    and group should be set to uid=491(elasticsearch)
    group=491(elasticsearch). Directory is not owned by any package.*
  - **/etc/elasticsearch/** *Directory is not owned by any package.*
      - **elasticsearch.yml** *Elasticsearch config file, mounted into
        the Elasticsearch docker container. File is not owned by any
        package.*
  - **/etc/graphite/** *Graphite config directory, mounted into the
    Graphite+Grafana+Nginx docker container. Directory is not owned by
    any package.*
      - **carbon.conf** *File is not owned by any package.*
      - **graphite.wsgi** *File is not owned by any package.*
      - **storage-schemas.conf** *File is not owned by any package.*
  - **/data1** *Elasticsearch DB directory, since FA08 is only a
    front-end for the ES cluster there is not a DB stored here*
  - **/mnt/systems/es\_backup** *arcts.value.storage.umich.edu:/arcts
    volume currently being used for ES backup*

## flux-admin07.arc-ts.umich.edu

#### Non Standard Services that should be up and running

  - **logstash** *Not owned by any package, runs
    /home/software/systems/logstash/logstash-1.4.2/bin/logstash. See the
    Path/Files dependencies for corresponding files in /etc*
  - **docker** (docker-io) *restarting this service will also restart
    the docker containers*

#### Non Standard Packages installed

  - **upstart-0.6.5-13.el6\_5.3.x86\_64**
  - **docker-io-1.6.2-3.el6.x86\_64**

#### Path/Files dependencies

  - **/etc/init.d/**
      - **logstash** *Starts
        /home/software/systems/logstash/logstash-1.4.2/bin/logstash*
  - **/etc/sysconfig/**
      - **logstash** *logstash init parameters*
  - **/etc/init/**
      - **elasticsearch.conf** *upstart script to start the docker
        container running Elasticsearch*
  - **/etc/elasticsearch/** *Directory is not owned by any package.*
      - **elasticsearch.yml** *Elasticsearch config file, mounted into
        the Elasticsearch docker container. File is not owned by any
        package.*
  - **/var/log/elasticsearch/** *Log directory for Elasticsearch,owner
    and group should be set to uid=491(elasticsearch)
    group=491(elasticsearch)*
  - **/data1** *Elasticsearch DB directory*
  - **/mnt/systems/es\_backup** *arcts.value.storage.umich.edu:/arcts
    volume currently being used for ES backup*

## flux-admin08.arc-ts.umich.edu

#### Aliases

  - **es.arc-ts.umich.edu**
  - **kibana.arc-ts.umich.edu**
  - **kibana4.arc-ts.umich.edu**

#### Non Standard Services that should be up and running

  - **httpd** (Apache)
  - **docker** (docker-io) *restarting this service will also restart
    the docker containers*

#### Non Standard Packages installed

  - **upstart-0.6.5-13.el6\_5.3.x86\_64**
  - **mod\_authz\_ldap-0.26-16.el6.x86\_64**
  - **mod\_wsgi-3.2-7.el6.x86\_64**
  - **mod\_ssl-2.2.15-45.el6.x86\_6**
  - **docker-io-1.6.2-3.el6.x86\_64**

#### Path/Files dependencies

  - **/etc/init/**
      - **kibana.conf** *upstart script to start the docker container
        running Kibana4 when the system is rebooted.*
      - **elasticsearch.conf** *upstart script to start the docker
        container running Elasticsearch when the system is rebooted.*
  - **/etc/httpd/conf.d/**
      - **es.conf** *VirtualHost config file for Elasticsearch*
      - **kibana.conf** *VirtualHost config file for Kibana3*
      - **kibana4.conf** *VirtualHost config file for Kibana4*
      - **ssl.conf** *Base SSL configuration file*
  - **/etc/pki/tls/certs/**
      - **es.arc-ts.umich.edu.crt** *InCommon signed cert for
        Elasticsearch web front-end*
      - **es.arc-ts.umich.edu.key** *Private key for Elasticsearch cert*
      - **kibana.arc-ts.umich.edu.crt** *InCommon signed for Kibana and
        Kibana4 web front-end*
      - **kibana.arc-ts.umich.edu.key** *Private key for Kibana cert*
      - **IncommonChain2015.crt** *CA chain for the InCommon signed
        certs*
  - **/etc/elasticsearch/**
      - **elasticsearch.yml** *Elasticsearch config file, mounted into
        the Elasticsearch docker container. File is not owned by any
        package.*
  - **/data1** *Elasticsearch DB directory, since FA08 is only a
    front-end for the ES cluster there is not a DB stored here*
  - **/var/log/elasticsearch/** *Log directory for Elasticsearch,owner
    and group should be set to uid=491(elasticsearch)
    group=491(elasticsearch). Directory is not owned by any package.*
  - **/mnt/systems/es\_backup** \_arcts.value.storage.umich.edu:/arcts
    volume currently being used for ES backup
