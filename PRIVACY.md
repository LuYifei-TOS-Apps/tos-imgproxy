# imgproxy on TOS privacy policy

The NAS administrator operates this self-hosted installation and controls its storage, access, logs, and backups.

## Processing and storage

The service reads the local image selected by the request path from the read-only directory mounted at `/images`. It decodes the image, applies the requested transformations in memory, and returns the result to the requesting client. The package stores no persistent copies of the transformed images. Local Docker logs may contain request paths, client addresses, status, timing, and errors.

## Sharing and external services

Anyone with access to the API can retrieve transformed copies of readable images whose paths they know. The default application allows local image sources and disables telemetry export. Package installation and updates can reach the TOS platform, GitHub Releases, and GitHub Container Registry to obtain the package and image. The NAS administrator is responsible for any additional proxy, caching or integrations they configure.

## Retention and data requests

Originals remain in the mounted host folder until their owner replaces or deletes them. The NAS administrator manages Docker log retention and any backed-up copies. For access, correction, or deletion, contact the NAS administrator. Before uninstalling, identify the image folder and check the intended TOS data removal options.

Limit access to the API and stage only images intended for its users in the read-only mount. For package support, open an issue in this repository without private image names, unredacted logs or credentials.
