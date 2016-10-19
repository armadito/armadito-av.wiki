Source reorg (bis)
==================

Current directories
-------------------

- `build`

	scrips, projects, packaging...

- `doc`

	obsolete man page for linux

- `json`

	json for old UI and for bases update

- `libarmadito/conf`

	armadito configuration files

- `libarmadito/include`

	library installed includes

- `libarmadito/include/os`

	os specific functions headers

- `libarmadito/pkgconfig`

	pkg-config for linux configuration file

- `libarmadito/src`

	sources

- `libarmadito/src/linux/builtin-modules`

	linux modules for alert, on-demand and quarantine

- `libarmadito/src/linux/os`

	linux os specific functions 

- `libarmadito/src/windows/builtin-modules`

	windows modules for alert, on-demand and quarantine

- `libarmadito/src/windows/os`

	windows modules for alert, on-demand and quarantine

- `libarmadito/include/config`

	configure.ac generated header and similar for windows

- `linux/modules/on-access-linux/scripts`

	on-access for linux, various scripts

- `linux/modules/on-access-linux/src`

	on-access for linux, sources

- `linux/modules/on-access-linux/conf`

	on-access for linux, configuration file

- `linux/modules/on-access-linux/tests`

	on-access for linux, tests

- `linux/service`

	linux service script

- `linux/tools`

	linux command-line tools sources

- `linux/daemon`

	linux daemon sources

- `linux/net`

	linux network funcntions sources

- `windows/service`

	windows service sources

- `windows/service/MessageText`

	windows service event log utils sources

- `windows/utils`

	windows utils (db?) sources

- `tests`

	some tests

- `tests/web`

	web server tests

- `tests/web/images`

	web server test images

- `tests/web/styles`

	web server test css



Reorg (to be completed)
-----------------------

libarmadito/include/libarmadito

- move to include/libarmadito
- remove all unnecessary files (8 files); only necessary: handle.h info.h log.h module.h status.h stdpaths.h

libarmadito/include/config

- move to toplevel

libarmadito/include/os

???

libarmadito/conf

- move to toplevel

libarmadito/src

- may be move to src/lib ?
- split what is in the lib and what is not

json/updatedb
- move to trash

json/ui
- depends on new IPC, may be move to /ipc and remove reverse path

linux/daemon
- move api.* apihandler.* httpd.* to /httpd
- remove tcpsockserver.*
- reorganize service/