### Installing pyforest tutorial 

Microsoft Windows \[Version 10.0.22631.6060]

(c) Microsoft Corporation. All rights reserved.

This conda terminal was opened using the anaconda navigator. 

(base) C:\\Users\\Aria> conda --version

conda 24.11.3

This is used for verifying conda is installed but checking the version. 

(base) C:\\Users\\Aria> conda info --envs

This helps to confirm the conda environment

\# conda environments:

\#

base                 \* C:\\Users\\Aria\\anaconda3





(base) C:\\Users\\Aria> pip install --upgrade pyforest

This section is when pyforest is installed. 

Collecting pyforest

&nbsp; Using cached pyforest-1.1.2-py2.py3-none-any.whl

Installing collected packages: pyforest

Successfully installed pyforest-1.1.2



(base) C:\\Users\\Aria> python -m pyforest install\_extentions

Usage: python -m pyforest <command>

&nbsp;   <command>: one of install\_extensions, install\_nbextension, install\_labextension

installs notebook/lab extensions

This section installed all extentions for such as the lazy import\* to work



Finally, this is used to verify that pyforest is installed by checking the metadata or the specificstion of pyforest



(base) C:\\Users\\Aria> pip show pyforest

Name: pyforest

Version: 1.1.2

Summary: Lazy-import of all popular Python Data Science libraries. Stop writing the same imports over and over again.

Home-page: https://github.com/8080labs/pyforest/

Author: Florian Wetschoreck, Guido Drechsel, Tobias Krabel

Author-email: info@8080labs.com

License: mit

Location: C:\\Users\\Aria\\anaconda3\\Lib\\site-packages

Requires:

Required-by:

