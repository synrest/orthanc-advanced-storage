# Orthanc advanced storage plugin

This [Orthanc](https://www.orthanc-server.com) plugin implements an advanced
storage plugin for Orthanc allowing to customize the storage structure and
file names and supports multiple root storage (or disks).





\## Custom NamingScheme extensions



This fork adds two optional transformations to the Advanced Storage

`NamingScheme` for creating portable, human-readable storage paths.



\### `date()`



Formats an 8-character DICOM date (`YYYYMMDD`) as `YYYY-MM-DD`.



Example:



&#x20;   {date(StudyDate)}



&#x20;   20250630

&#x20;   → 2025-06-30



\### `slug()`



Converts a DICOM string into a filesystem-friendly ASCII representation.



Example:



&#x20;   {slug(StudyDescription)}



&#x20;   Corazón Angio Pulmonar

&#x20;   → Corazon\_Angio\_Pulmonar



The transformation only affects the generated filesystem path.

It does not modify the original DICOM metadata.



\### Example



&#x20;   {PatientID}/{date(StudyDate)}\_{slug(StudyDescription)}/{pad4(SeriesNumber)}-{pad6(InstanceNumber)}-{UUID}{.ext}



produces paths such as:



&#x20;   101892/

&#x20;   └── 2025-06-30\_Corazon\_Angio\_Pulmonar/

&#x20;       ├── 0001-000001-<UUID>.dcm

&#x20;       └── 0025-000001-<UUID>.dcm

