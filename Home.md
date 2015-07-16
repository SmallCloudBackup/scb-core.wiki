# Small Cloud Backup - component architecture
There are several types of components split by their purpose and part in the backup process.
* Service - a remote cloud-based service. Modules of this type provide authentication, application API key management etc. When job runs all require services are up and running and connected.
* Source - a source of data to backup. Each source is bound to a specific Service and it uses service's facilities to fetch the requested data.
* Transformation - any sort of transformation that can be applied to source artifacts (compression, encryption, versioning).
* Sink - backup storage service (i.e. box.net, Dropbox, remote SFTP/SCP, S3 etc.). SCB never stores backups by itself.
* Task - a specific action to extract data from source, perform necessary transformations and send it to sink.
* Notification - provides notifications to DevOps about progress of the process.