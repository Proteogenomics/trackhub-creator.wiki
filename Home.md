## Application Architecture
Along the following lines, there is a description of the different folders that are part of the application.

#### /bin
Contains well known locations to the binary files of the external tools used by the application, e.g. _cluster-file-exporter_, _PoGo_, etc.

#### /config
This folders holds all the configuration files, application and module wide, usually in JSON format.

There is a linked submodule, _private_, that contains sensitive configuration data, hosted in a private repository.

#### /data_formats
This is a helper module that contains _helpers_ for dealing with different data formats. At this iteration of the software, it mainly provides file format conversion for _Bed_ files into _BigBed_ files.

As for most of the modules that are shipped with the application, it counts on a _config_manager_ that manages module wide configuration.

#### /docs
It is a placeholder for documentation related to the application, although the general preference is having all the documentation available on-line, it may be useful for documenting some parts of the application itself from the point of view of the processing it models, or some external tools used by the application.

#### /download_manager
This module contains a _Download Manager_ for the application, that will grab files from the internet in a multithreaded way. An example on how to use this module for downloading files from the internet can be found in the _unit tests_.

#### /ensembl
Ensembl services, through a [REST API](https://rest.ensembl.org), are used for processing _species_ data, and gathering _protein sequence_ and _genome reference_ files, e.g. for producing _Bed_ files that are part of the _trackhub_ creation process. This module contains service wrappers for accessing all that information and automatically grab those data files from the internet.

####  /hpc
An HPC environment may be present when running the application, this module models the detection and interaction with such an environment. This is useful in cases when, for example, we want to parallelize subtasks by fully leveraging the computing system available.

As with other modules in the application, it counts on a _Configuration Manager_ to shape some aspects of the module.

#### /logs
Everytime the application is launched, a _session_ is started, and two log files are created, associated with that running session, with two different suffixes:
- _debug_, contains all log messages down to _debug_ level.
- _info_, contains only those log messages that are _info_ or upper logging level.

#### /parallel
Within this module, base classes and factories provide scaffolding for parallelizing subtasks as either separated threads (at this iteration of the software) or HPC jobs. A simple _Manager_ implementation is provided for dealing with launching multiple parallel subtasks and waiting for them to finish, as well as error handling.

#### /pipelines
Available pipelines **must** be placed in this folder, and they should follow a similar structure to the one in _template_pipeline.py_, also using it as the "abstract base" definition of a pipeline for best integration results.

Examples on how to extend the application with more pipelines can be taken from the ones already shipped with the application in this iteration:
- _create_trackhub_for_project_
- _ensembl_data_collector_
- _pride_cluster_export_
- _publish_trackhub_

#### /pogo
[PoGo](https://github.com/cschlaffner/PoGo) is used by the application to create the _Bed_ files that will be part (as _BigBed_) of the newly created trackhub. This module implements the models for working with this external tool.

#### /resources
This folder is a _well known_ location for the application, it is devoted to resources (mainly data assets) used by the application when running a pipeline, e.g. the mirrored Ensembl data.

#### /run
Everytime a pipeline is launched with this application, a new session is started, and a **unique** _working directory_ is created for that session to mess with, within this folder.

#### /scripts
Launching helper scripts for the different pipelines are provided here as either a private or public submodule link, depending on whether they contain sensitive information or not.

They all have to be called from the application root directory to work correctly, and some of them already contain an HPC job profile definition.

Some of the scripts already linked to the application (some of them are private, so the corresponding access rights are required)

##### commons/helper_functions.sh
Public common helper functions.

##### commons-priv/*
General environment cleaning and preparation scripts that are private, as they contain sensitive information.

##### create_trackhub_for_project/launch_pipeline_for_project.sh
This helper script will launch the trackhub creation pipeline for the given project.
>usage:
>
> launch_pipeline_for_project.sh <absolute_path_to_json_formatted_project_description_file>

##### ensembl_data_collector/launch_pipeline_for_pride_taxonomies.sh
When using this application with [PRIDE](https://www.ebi.ac.uk/pride/archive/) data, this pipeline will mirror all the Ensembl required data locally, for all the taxonomies that are used in PRIDE and available on Ensembl, this way we avoid race conditions when running the application in parallel for multiple projects or PRIDE Cluster data.

##### pride-cluster-export/ebi-lsf-launch-pipeline.sh
This is the main launching script for the pipeline that creates and publishes / updates a trackhub for PRIDE Cluster data. All the other scripts in this same folder are helpers supporting this one.

##### publish_trackhub/publish_trackhub.sh
A launcher script for the pipeline that, given a project trackhub description file, it will publish / update it on the [Trackhub Registry](https://www.trackhubregistry.org/).
>usage:
>
> publish_trackhub.sh <trackhub_registry_username> <trackhub_registry_password> <absolute_path_to_project_trackhub_description_file>

#### /tests
All unit tests shipped with the application are in this folder, and they can be triggered by the following command within the application root folder
> make tests

#### /toolbox
The Toolbox module contains helper functions for dealing with _assemblies_, _rest requests_, _folders_, etc.

#### /trackhub
An abstraction layer modeling trackhubs, tracks and the registration service is implemented by this module. As it is the case of other modules, it counts on a _Configuration Manager_ for modifying some aspects of its business logic.

### main_app.py
Is the main entry point for running the application, and '--help' can be used to obtain more information on the supported parameters.

## Managing Dependencies
Application _Python_ dependencies are managed via the _requirements.txt_ file, and they can be automatically updated by the following command
> make update_requirements_file
