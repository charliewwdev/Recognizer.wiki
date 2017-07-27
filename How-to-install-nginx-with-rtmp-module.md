
`yum install  install build-essential libpcre3 libpcre3-dev libssl-dev`

`yum groupinstall "Development Tools"`

`mkdir ~/working`

`cd ~/working`

`wget https://nginx.org/download/nginx-1.13.3.tar.gz`

`wget https://github.com/arut/nginx-rtmp-module/archive/master.zip`

`yum install unzip`

`tar -zxvf nginx-1.13.3.tar.gz`
`unzip master.zip`

`cd nginx-1.13.3`
`./configure --with-http_ssl_module --add-module=../nginx-rtmp-module-master`

You may get some errors like the following

./configure: error: the HTTP rewrite module requires the PCRE library.
You can either disable the module by using --without-http_rewrite_module
option, or install the PCRE library into the system, or build the PCRE library
statically from the source with nginx by using --with-pcre= option.
To fix it, enter
`# yum install pcre-devel.x86_64`

/configure: error: SSL modules require the OpenSSL library.
You can either do not enable the modules, or install the OpenSSL library
into the system, or build the OpenSSL library statically from the source
with nginx by using --with-openssl= option.
To fix it, enter

`# yum install openssl.x86_64 openssl-devel.x86_64`