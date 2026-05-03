### 通过编译angine和tongsuo ，使angine支持国密ssl证书\lua等功能，
##安装需要的依赖，本次安装为centos7.9环境和银河麒麟v10环境下测试成功，以及编译进去部分模块  
##centos7、KylinV10SP3 环境编译安装angie
##[root@MiWiFi-RA67-srv angie-other-modules]# uname -a
##Linux MiWiFi-RA67-srv 5.9.0-arm-64 #20.10 SMP PREEMPT Wed Oct 14 12:04:42 MSK 2020 aarch64 aarch64 aarch64 GNU/Linux
##[root@MiWiFi-RA67-srv angie-other-modules]# cat /etc/os-release 
##NAME="CentOS Linux"
##VERSION="7 (AltArch)"
##ID="centos"
##ID_LIKE="rhel fedora"
##VERSION_ID="7"
##PRETTY_NAME="CentOS Linux 7 (AltArch)"
##ANSI_COLOR="0;31"
##CPE_NAME="cpe:/o:centos:centos:7:server"
##HOME_URL="https://www.centos.org/"
##BUG_REPORT_URL="https://bugs.centos.org/"
##
##CENTOS_MANTISBT_PROJECT="CentOS-7"
##CENTOS_MANTISBT_PROJECT_VERSION="7"
##REDHAT_SUPPORT_PRODUCT="centos"
##REDHAT_SUPPORT_PRODUCT_VERSION="7"
#
#
#[root@161 ]#mkdir /usr/local/angie-other-modules
#
##安装lua环境
##现在已经打包为luajit2-yuanma20260503.tar，需要提前安装完成lua环境后，才能--add-module调用第三方lua库，
##--------------------------------------------------------------------------
##因为 ngx_http_lua_module 模块需要依赖 LuaJIT 2.x 引擎，但你的系统里还没有安装，或者 configure 脚本没有找到它。
##你需要手动安装 LuaJIT，并告诉 angie 它的位置。请按照以下步骤操作：
## 1. 下载 LuaJIT 源码（推荐 2.1 版本分支）
#[root@161 ]#cd /usr/local/angie-other-modules/
#[root@161 ]#git clone https://github.com/openresty/luajit2.git
#[root@161 ]#cd luajit2
## 2. 编译并安装（默认会安装到 /usr/local 目录下）
#[root@161 ]#make && make install
#
## 设置 LuaJIT 的头文件和库文件路径
#[root@161 ]#export LUAJIT_LIB=/usr/local/lib
#[root@161 ]#export LUAJIT_INC=/usr/local/include/luajit-2.1
#
## 为了让系统能找到 LuaJIT 的动态链接库，将其加入系统库配置
#[root@161 ]#echo "/usr/local/lib" >> /etc/ld.so.conf
#[root@161 ]#ldconfig
##--------------------------------------------------------------------------
#
#[root@161 ]#yum install -y wget gcc  gcc-c++ make  pcre pcre-devel zlib zlib-devel geoip-devel  perl-IPC-Cmd perl perl-Data-Dumper perl-Text-Template gzip openssl-devel make
#[root@161 ]#cd /usr/local/angie-other-modules
#[root@161 ]#unzip headers-more-nginx-module-master20260501.zip 
#[root@161 ]#tar -xf nginx-module-vts20260501.tar  
#[root@161 ]#tar -xf ngx_cache_purge20260501.tar 
#[root@161 ]#tar -xf zlib.tar.gz
#[root@161 ]#unzip lua-nginx-module-master.zip
#[root@161 ]#unzip stream-lua-nginx-module-master.zip
#[root@161 ]#tar -xf tongsuo-8.4.0-20260502.tar
#[root@161 ]#tar -xf angie-1.11.4-20260502.tar  -C /usr/local/
#[root@161 ]# cd /usr/local/angie-1.11.4-20260502/
##注意此处--with-openssl=../Tongsuo-8.4.0/ 为下载的源码目录，不是编译后的目录！！！
#[root@161 Tongsuo-8.4.0]# 
#./configure \
#--prefix=/usr/local/angie \
#--with-pcre \
#--with-zlib=/usr/local/angie-other-modules/zlib-1.3.2 \
#--with-cc-opt="-I/usr/local/include -I/usr/include" \
#--with-ld-opt="-L/usr/local/lib -L/usr/lib64 -Wl,-rpath -lm -ldl" \
#--with-openssl=/usr/local/angie-other-modules/tongsuo-8.4.0-20260502/ \
#--with-openssl-opt="enable-ntls no-asm" \
#--with-ntls \
#--add-module=/usr/local/angie-other-modules/nginx-module-vts \
#--add-module=/usr/local/angie-other-modules/headers-more-nginx-module-master \
#--add-module=/usr/local/angie-other-modules/ngx_cache_purge \
#--add-module=/usr/local/angie-other-modules/stream-lua-nginx-module-master \
#--add-module=/usr/local/angie-other-modules/lua-nginx-module-master \
#--with-http_ssl_module \
#--with-http_v2_module \
#--with-http_realip_module \
#--with-http_addition_module \
#--with-http_sub_module \
#--with-http_dav_module \
#--with-http_flv_module \
#--with-http_mp4_module \
#--with-http_gunzip_module \
#--with-http_gzip_static_module \
#--with-http_auth_request_module \
#--with-http_random_index_module \
#--with-http_secure_link_module \
#--with-http_slice_module \
#--with-http_stub_status_module \
#--with-stream \
#--with-stream_ssl_module \
#--with-stream_ssl_preread_module \
#--with-stream_realip_module \
#--with-stream_mqtt_preread_module \
#--with-mail \
#--with-stream_acme_module \
#--with-http_acme_module \
#--with-http_auth_request_module \
#--with-http_addition_module \
#--with-threads \
#--with-file-aio \
#--with-http_geoip_module \
#--with-http_geoip_module=dynamic \
#--with-http_gunzip_module \
#--with-http_image_filter_module \
#--with-http_image_filter_module=dynamic \
#--with-http_mp4_module \
#--with-mail_ssl_module
#
#[root@161 Tongsuo-8.4.0]# make -j1
#[root@161 Tongsuo-8.4.0]# make install
#
#[root@localhost sbin]# ./angie -V
#Angie version: Angie/1.12.0
#nginx version: nginx/1.29.8
#built on Sun, 03 May 2026 14:35:18 GMT
#built by gcc 4.8.5 20150623 (Red Hat 4.8.5-44) (GCC) 
#built with OpenSSL 3.5.4 21 Mar 2026
#TLS SNI support enabled
#configure arguments: --prefix=/usr/local/angie --with-pcre --with-zlib=/usr/local/angie-other-modules/zlib-1.3.2 --with-cc-opt='-I/usr/local/include -I/usr/include' --with-ld-opt='-L/usr/local/lib -L/usr/lib64 -Wl,-rpath -lm -ldl' --with-openssl=/usr/local/angie-other-modules/tongsuo-8.4.0-20260502/ --with-openssl-opt='enable-ntls no-asm' --with-ntls --add-module=/usr/local/angie-other-modules/nginx-module-vts --add-module=/usr/local/angie-other-modules/headers-more-nginx-module-master --add-module=/usr/local/angie-other-modules/ngx_cache_purge --add-module=/usr/local/angie-other-modules/stream-lua-nginx-module-master --add-module=/usr/local/angie-other-modules/lua-nginx-module-master --with-http_ssl_module --with-http_v2_module --with-http_realip_module --with-http_addition_module --with-http_sub_module --with-http_dav_module --with-http_flv_module --with-http_mp4_module --with-http_gunzip_module --with-http_gzip_static_module --with-http_auth_request_module --with-http_random_index_module --with-http_secure_link_module --with-http_slice_module --with-http_stub_status_module --with-stream --with-stream_ssl_module --with-stream_ssl_preread_module --with-stream_realip_module --with-stream_mqtt_preread_module --with-mail --with-stream_acme_module --with-http_acme_module --with-http_auth_request_module --with-http_addition_module --with-threads --with-file-aio --with-http_geoip_module --with-http_geoip_module=dynamic --with-http_gunzip_module --with-http_image_filter_module --with-http_image_filter_module=dynamic --with-http_mp4_module --with-mail_ssl_module
#
