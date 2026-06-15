
# GHCR Artifact Store Layout

GHCR stores LLAR artifacts as OCI artifacts. One package stores all versions of one module. One tag stores all matrix variants of one version.

```text
package = ghcr.io/<owner>/<module>
tag     = <version>
matrix  = OCI index manifest annotation org.llar.matrix = <MatrixStr>
blob    = artifact archive layer
```

Storage layout:

```text
ghcr.io/<owner>/<module>:<version>
  OCI image index
    manifest entry
      annotations:
        org.llar.matrix = <MatrixStr>
      platform:
        os           = <os>
        architecture = <arch>
      image manifest
        layer
          media type = application/vnd.oci.image.layer.v1.tar+gzip
          content    = artifact.tar.gz
```

`platform.os` and `platform.architecture` should be filled when the selected matrix has those values. Artifact matching uses `org.llar.matrix`.

The artifact URL points to the archive blob:

```text
https://ghcr.io/v2/<owner>/<module>/blobs/sha256:<digest>
```

Public GHCR blob downloads use:

```http
Authorization: Bearer Qq==
```