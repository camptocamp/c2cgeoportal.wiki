Hi! My name is Vladimir Bellini from Buenos Aires, Argentina.

I really don't know where else or how else to contact people that is collaborating with this great project.

I was trying to install c2cgeoportal with integrator Doc (http://docs.camptocamp.net/c2cgeoportal/integrator/create_application.html) and im having lots of errors at the ./buildout/bin/buildout step.

Here is a copy of what is happening on my linux console:

There's a cleaner version here: http://pastebin.com/i0JrqRqp (not-public only-by-link)


***
**[root@localhost opt]# cat /proc/version**

Linux version 2.6.18-308.el5 (mockbuild@builder10.centos.org) (gcc version 4.1.2 20080704 (Red Hat 4.1.2-52)) #1 SMP Tue Feb 21 20:06:06 EST 2012
 
**[root@localhost opt]# uname -a**

Linux localhost.localdomain 2.6.18-308.el5 #1 SMP Tue Feb 21 20:06:06 EST 2012 x86_64 x86_64 x86_64 GNU/Linux
 
**[root@localhost opt]# pwd**

/opt


_**"To be able to create a c2cgeoportal application you need to have the following installed on your system:**_

_**- Git. In most cases you will want to use Git as the revision control system for your c2cgeoportal application.**_

_**- Python 2.7 or 2.6. Python 3.x is not yet supported."**_
 
**[root@localhost opt]# which git**

/usr/local/bin/git

**[root@localhost opt]# git --version**

git version 1.7.9

 
**[root@localhost c2cgeoportal]# which python**

/usr/local/bin/python

**[root@localhost c2cgeoportal]# python -V**

Python 2.7

 
(ssh key for git already created with my git user 'vlasvlasvlas')
 
 
 
_**"To install c2cgeoportal you first need to clone the c2cgeoportal repository from GitHub:"**_
 

**[root@localhost opt]# git clone git@github.com:camptocamp/c2cgeoportal.git**

Cloning into 'c2cgeoportal'...
Enter passphrase for key '/root/.ssh/id_rsa':
remote: Counting objects: 13797, done.
remote: Compressing objects: 100% (5058/5058), done.
remote: Total 13797 (delta 8541), reused 13454 (delta 8279)
Receiving objects: 100% (13797/13797), 51.34 MiB | 654 KiB/s, done.
Resolving deltas: 100% (8541/8541), done.
 

**[root@localhost opt]# cd c2cgeoportal/**
  
 
_**"Than you should checkout the branch or tag of the version you want to install:"**_
 
**[root@localhost c2cgeoportal]# git checkout 1.3**

Branch 1.3 set up to track remote branch 1.3 from origin.
Switched to a new branch '1.3'
 
**[root@localhost c2cgeoportal]# git submodule update --init**

Submodule 'c2cgeoportal/static/lib/openlayers' (git@github.com:openlayers/openlayers.git) registered for path 'c2cgeoportal/static/lib/openlayers'
Cloning into 'c2cgeoportal/static/lib/openlayers'...
Enter passphrase for key '/root/.ssh/id_rsa':
remote: Counting objects: 52201, done.
remote: Compressing objects: 100% (11766/11766), done.
remote: Total 52201 (delta 40654), reused 51026 (delta 39627)
Receiving objects: 100% (52201/52201), 10.56 MiB | 938 KiB/s, done.
Resolving deltas: 100% (40654/40654), done.
Submodule path 'c2cgeoportal/static/lib/openlayers': checked out '38813af5e3de95b4cdeb21029a35fb058dabd4c4'
 
 
 
_**"Now run the bootstrap.py script to boostrap the Buildout environment:"**_
 
**[root@localhost c2cgeoportal]# python bootstrap.py --version 1.5.2 --distribute --download-base \**

**>     http://pypi.camptocamp.net/distribute-0.6.22_fix-issue-227/ --setup-source \**

**>     http://pypi.camptocamp.net/distribute-0.6.22_fix-issue-227/distribute_setup.py**

Downloading http://pypi.camptocamp.net/distribute-0.6.22_fix-issue-227/distribute-0.6.22.tar.gz
Extracting in /tmp/tmpyModGQ
Now working in /tmp/tmpyModGQ/distribute-0.6.22
Building a Distribute egg in /tmp/tmpgpmky9
/tmp/tmpgpmky9/distribute-0.6.22-py2.7.egg
Creating directory '/opt/c2cgeoportal/buildout/bin'.
Creating directory '/opt/c2cgeoportal/buildout/parts'.
Creating directory '/opt/c2cgeoportal/buildout/eggs'.
Creating directory '/opt/c2cgeoportal/buildout/develop-eggs'.
Generated script '/opt/c2cgeoportal/buildout/bin/buildout'.
 
 
 
_**"Build c2cgeoportal:"**_

 
**[root@localhost c2cgeoportal]# ./buildout/bin/buildout**

Getting distribution for 'lovely.buildouthttp'.

warning: no files found matching '*.conf' under directory 'src'

warning: no files found matching '*.html' under directory 'src'

warning: no files found matching '*.jpg' under directory 'src'

warning: no files found matching '*.png' under directory 'src'

Got lovely.buildouthttp 0.4.7.

Getting distribution for 'buildout.dumppickedversions'.

Got buildout.dumppickedversions 0.5.

Getting distribution for 'z3c.recipe.scripts==1.0.1'.

Got z3c.recipe.scripts 1.0.1.

Getting distribution for 'zc.recipe.egg==1.3.2'.

Got zc.recipe.egg 1.3.2.

Getting distribution for 'evg.recipe.activate==0.5'.

Got evg.recipe.activate 0.5.

Installing eggs.

Getting distribution for 'c2cgeoportal'.

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

zip_safe flag not set; analyzing archive contents...

ipdbplugin: module MAY be using inspect.trace

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

zip_safe flag not set; analyzing archive contents...

noseprogressive.tests.test_utils: module references __file__

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

zip_safe flag not set; analyzing archive contents...

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

warning: no previously-included files matching '*.pyc' found anywhere in distribution

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'message_extractors'

  warnings.warn(msg)

warning: no files found matching '*.ini'

warning: no files found matching '*.rst'

warning: no files found matching '*.pt' under directory 'c2cgeoportal'

warning: no files found matching '*.mak' under directory 'c2cgeoportal'

no previously-included directories found matching 'buildout'

warning: no previously-included files found matching 'buildout.cfg'

warning: no previously-included files found matching 'bootstrap.py'

warning: no previously-included files found matching '.installed.cfg'

no previously-included directories found matching 'c2cgeoportal/tests'

no previously-included directories found matching 'c2cgeoportal/static/examples
'
no previously-included directories found matching 'c2cgeoportal/static/adminapp/js'

no previously-included directories found matching 'c2cgeoportal/static/adminapp/css'

no previously-included directories found matching 'c2cgeoportal/static/lib/checkboxtree/library'

warning: no previously-included files found matching 'c2cgeoportal/static/lib/checkboxtree/index.html'

warning: no previously-included files found matching
'c2cgeoportal/static/lib/checkboxtree/jquery.checkboxtree.css'

warning: no previously-included files found matching 'c2cgeoportal/static/lib/checkboxtree/jquery.checkboxtree.js'

warning: no previously-included files found matching 'c2cgeoportal/static/lib/checkboxtree/minify.sh'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/apidoc_config'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/art'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/build'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/doc'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/doc_config'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/examples'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/lib'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/tests'

no previously-included directories found matching 'c2cgeoportal/static/lib/openlayers/tools'

Not found: ./c2cgeoportal/tests/testegg/dist/testegg-1.0.tar.gz

Got c2cgeoportal 1.3.1.

Getting distribution for 'dogpile.cache==0.4.0'.

warning: no files found matching '*.jpg' under directory 'docs'

warning: no files found matching '*.sty' under directory 'docs'

warning: no files found matching '*.dat' under directory 'tests'

warning: no files found matching 'distribute_setup.py'

warning: no files found matching 'test.cfg'

no previously-included directories found matching 'docs/build/output'

Got dogpile.cache 0.4.0.

Getting distribution for 'PyYAML==3.10'.

build/temp.linux-x86_64-2.7/check_libyaml.c:2:18: error: yaml.h: No such file or directory

build/temp.linux-x86_64-2.7/check_libyaml.c: In function âmainâ:

build/temp.linux-x86_64-2.7/check_libyaml.c:5: error: âyaml_parser_tâ undeclared (first use in this function)

build/temp.linux-x86_64-2.7/check_libyaml.c:5: error: (Each undeclared identifier is reported only once

build/temp.linux-x86_64-2.7/check_libyaml.c:5: error: for each function it appears in.)

build/temp.linux-x86_64-2.7/check_libyaml.c:5: error: expected â;â before âparserâ

build/temp.linux-x86_64-2.7/check_libyaml.c:6: error: âyaml_emitter_tâ undeclared (first use in this function)

build/temp.linux-x86_64-2.7/check_libyaml.c:6: error: expected â;â before âemitterâ

build/temp.linux-x86_64-2.7/check_libyaml.c:8: warning: implicit declaration of function âyaml_parser_initializeâ

build/temp.linux-x86_64-2.7/check_libyaml.c:8: error: âparserâ undeclared (first use in this function)

build/temp.linux-x86_64-2.7/check_libyaml.c:9: warning: implicit declaration of function âyaml_parser_deleteâ

build/temp.linux-x86_64-2.7/check_libyaml.c:11: warning: implicit declaration of function âyaml_emitter_initializeâ

build/temp.linux-x86_64-2.7/check_libyaml.c:11: error: âemitterâ undeclared (first use in this function)

build/temp.linux-x86_64-2.7/check_libyaml.c:12: warning: implicit declaration of function âyaml_emitter_deleteâ

 
libyaml is not found or a compiler error: forcing --without-libyaml

(if libyaml is installed correctly, you may need to

 specify the option --include-dirs or uncomment and

 modify the parameter include_dirs in setup.cfg)

zip_safe flag not set; analyzing archive contents...

Got PyYAML 3.10.

Getting distribution for 'simplejson==2.6.2'.

simplejson/_speedups.c: In function âencoder_listencode_objâ:

simplejson/_speedups.c:2269: warning: comparison of distinct pointer types lacks a cast

simplejson/_speedups.c:2269: warning: passing argument 2 of âPyType_IsSubtypeâ from incompatible pointer type

zip_safe flag not set; analyzing archive contents...

simplejson.tests.__init__: module references __file__

Got simplejson 2.6.2.

Getting distribution for 'JSTools==0.6'.

Got JSTools 0.6.

Getting distribution for 'tileforge==0.2'.

no previously-included directories found matching 'tileforge/tests'

no previously-included directories found matching 'docs'

no previously-included directories found matching 'collectd'

no previously-included directories found matching 'etc'

no previously-included directories found matching 'buildout'

no previously-included directories found matching 'bootstrap.py'

Got tileforge 0.2.

Getting distribution for 'OWSLib==0.6.0'.

zip_safe flag not set; analyzing archive contents...

tests.test_doctests: module references __file__

tests.coverage: module references __file__

tests.runalldoctests: module references __file__

Got OWSLib 0.6.0.

Getting distribution for 'GeoAlchemy==0.7.1'.

Got GeoAlchemy 0.7.1.

Getting distribution for 'GeoFormAlchemy==0.4'.

Got GeoFormAlchemy 0.4.

Getting distribution for 'fanstatic==0.15'.

warning: no previously-included files found matching '.installed.cfg'

Got fanstatic 0.15.

Getting distribution for 'js.jqgrid==4.3.1-1'.

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'mainainer'
  warnings.warn(msg)

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'mainainer_email'
  warnings.warn(msg)

Got js.jqgrid 4.3.1-1.

Getting distribution for 'js.jquery==1.7.1'.

Got js.jquery 1.7.1.

Getting distribution for 'fa.jquery==0.9.5'.

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'message_extractors'

  warnings.warn(msg)

warning: no previously-included files found matching 'compressor.py'

warning: no files found matching '*.gif' under directory 'fa'

warning: no files found matching '*.jpg' under directory 'fa'

Got fa.jquery 0.9.5.

Getting distribution for 'pyramid-formalchemy==0.4.3'.

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'message_extractors'

  warnings.warn(msg)

warning: no files found matching '*.js' under directory 'pyramid_formalchemy'

warning: no files found matching '*.gif' under directory 'pyramid_formalchemy'

warning: no files found matching '*.jpg' under directory 'pyramid_formalchemy'

Got pyramid-formalchemy 0.4.3.

Getting distribution for 'Babel==0.9.6'.

Got Babel 0.9.6.

Getting distribution for 'httplib2==0.7.7'.

zip_safe flag not set; analyzing archive contents...

httplib2.__init__: module references __file__
Got httplib2 0.7.7.

Getting distribution for 'papyrus-ogcproxy==0.2dev1'.

/usr/local/lib/python2.7/distutils/dist.py:267: UserWarning: Unknown distribution option: 'paster_plugins'
  warnings.warn(msg)

warning: no files found matching '*.txt'

warning: no files found matching '*.ico' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.png' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.css' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.gif' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.jpg' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.pt' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.txt' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.mak' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.mako' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.js' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.html' under directory 'papyrus_ogcproxy'

warning: no files found matching '*.xml' under directory 'papyrus_ogcproxy'

Got papyrus-ogcproxy 0.2dev1.

Getting distribution for 'papyrus==0.10dev1'.

no previously-included directories found matching 'doc/.build'

Got papyrus 0.10dev1.

Getting distribution for 'pyramid-tm==0.5'.

Got pyramid-tm 0.5.

Getting distribution for 'sqlahelper==1.0'.

no previously-included directories found matching 'docs/_build'

warning: no previously-included files matching '*.pyc' found anywhere in distribution
Got SQLAHelper 1.0.

Getting distribution for 'sqlalchemy-migrate==0.7.2'.

warning: no files found matching '*' under directory 'tests'

warning: no previously-included files matching '*pyc' found anywhere in distribution

warning: no previously-included files found matching '.hgtags'

warning: no previously-included files matching '*' found under directory 'docs/_build'
zip_safe flag not set; analyzing archive contents...

migrate.tests.__init__: module references __file__

migrate.tests.integrated.test_docs: module references __file__

migrate.tests.versioning.test_template: module references __path__

migrate.versioning.api: module MAY be using inspect.getsource
Got sqlalchemy-migrate 0.7.2.

Getting distribution for 'sqlalchemy==0.7.9'.

warning: no files found matching '*.jpg' under directory 'doc'

no previously-included directories found matching 'doc/build/output'

zip_safe flag not set; analyzing archive contents...

Got SQLAlchemy 0.7.9.

Getting distribution for 'psycopg2==2.4.5'.

Error: pg_config executable not found.

 
Please add the directory containing pg_config to the PATH

or specify the full executable path with the option:

 

    python setup.py build_ext --pg-config /path/to/pg_config build ...
 

or with the pg_config option in 'setup.cfg'.

error: Setup script exited with 1

An error occurred when trying to install psycopg2 2.4.5. Look above this message for any errors that were output by easy_install.

While:

  Installing eggs.

  Getting distribution for 'psycopg2==2.4.5'.

Error: Couldn't install: psycopg2 2.4.5

*************** PICKED VERSIONS ****************

[versions]

c2cgeoportal = 1.3.1


*************** /PICKED VERSIONS ***************




_**"To list the available skeletons/templates use the following command:"**_

**[root@localhost c2cgeoportal]# ./buildout/bin/pcreate -l**

-bash: ./buildout/bin/pcreate: No such file or directory


***



Thanks a lot. I really love this project, i'm just a student trying to install a local c2cgeportal in my Red Hat server :-)