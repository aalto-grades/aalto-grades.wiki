The repository should be compliant with the [REUSE](https://reuse.software/) specification, which maintains that every file must be marked with a machine-readable copyright and license notice. You may wish to install the [REUSE tool](https://github.com/fsfe/reuse-tool) to automatically add file headers and check for compliance.

By default, if a file was created by you, it should be marked with the copyright holder "The Aalto Grades Developers," carrying the [Expat (MIT) License](https://directory.fsf.org/wiki/License:Expat).

If you copy a file from elsewhere, please ensure that the file is licensed under an appropriate [free software](https://www.gnu.org/licenses/license-list.html#SoftwareLicenses) or [free documentation](https://www.gnu.org/licenses/license-list.html#DocumentationLicenses) license, and indicate the proper copyright holder and license of the file manually. Using the REUSE tool, this can be done with:
```
$ reuse annotate --year=1970 --copyright="John Doe" --license="SPDX-License-Identifier" file.ts
```

For uncommentable files, such as most JSON files, the REUSE tool may generate companion files with a `.license` extension. We do not want these files to be pushed, so for these uncommentable files, indicate the license and copyright holder in the `.reuse/dep5` file, following the [debian/copyright file format](https://www.debian.org/doc/packaging-manuals/copyright-format/1.0). However, as an exception to this rule, uncommentable files under `client/public` must include a `.license` companion file, because these files are directly served to users by the frontend.

You can check that your changes are REUSE compliant using:
```
$ reuse lint
```
