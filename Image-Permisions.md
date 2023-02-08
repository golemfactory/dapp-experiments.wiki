Image permisions

```
$ gvmkit-build nginx:stable
pull nginx:stable |███████████████| 1 in 9.5s (0.11/s)
Docker Image : sha256:08a6c969643e3285d869e20fb3c056994f2430c4b47a98a0273055a2ae22aa68
Entry Point  : '/docker-entrypoint.sh'
Working Dir  : <none>
Command      : 'nginx' '-g' 'daemon off;'
Volumes      : <none>
Env          :

     - PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
     - NGINX_VERSION=1.22.1
     - NJS_VERSION=0.7.7
     - PKG_RELEASE=1~bullseye

Warning: ENTRYPOINT is currently not supported.
You'll need to manually execute the entrypoint.

Warning: CMD is currently not supported.
You'll need to manually execute the command.

Output File  : docker-nginx-stable-08a6c96964.gvmi

extracting files |███████████████| 4403 in 2.5s (1792.51/s)
packing files |███████████████| 6145 in 8.6s (715.94/s)
reqc@pop-os:~$ sudo umount /tmp/smok
reqc@pop-os:~$ sudo mount -o loop docker-nginx-stable-08a6c96964.gvmi /tmp/smok
reqc@pop-os:~$ ls -al /tmp/smok
total 28
drwxr-xr-x 22 root root   409 Feb  8 15:25 .
drwxrwxrwt 37 root root 20480 Feb  8 15:26 ..
drwxr-xr-x  2 root root   920 Feb  2 01:00 bin
drwxr-xr-x  2 root root     3 Dec  9 20:15 boot
-rw-r--r--  1 root root    21 Jan  1  1970 .cmd
drwxr-xr-x  4 root root    52 Feb  8 15:25 dev
drwxr-xr-x  2 root root   124 Feb  4 10:52 docker-entrypoint.d
-rwxrwxr-x  1 root root  1616 Feb  4 10:52 docker-entrypoint.sh
-rwxr-xr-x  1 root root     0 Feb  8 15:25 .dockerenv
-rw-r--r--  1 root root    22 Jan  1  1970 .entrypoint
-rw-r--r--  1 root root   128 Jan  1  1970 .env
drwxr-xr-x 34 root root  1303 Feb  8 15:25 etc
drwxr-xr-x  2 root root     3 Dec  9 20:15 home
drwxr-xr-x  8 root root   117 Feb  2 01:00 lib
drwxr-xr-x  2 root root    43 Feb  2 01:00 lib64
drwxr-xr-x  2 root root     3 Feb  2 01:00 media
drwxr-xr-x  2 root root     3 Feb  2 01:00 mnt
drwxr-xr-x  2 root root     3 Feb  2 01:00 opt
drwxr-xr-x  2 root root     3 Dec  9 20:15 proc
drwx------  2 root root    46 Feb  2 01:00 root
drwxr-xr-x  3 root root    39 Feb  2 01:00 run
drwxr-xr-x  2 root root  1019 Feb  2 01:00 sbin
drwxr-xr-x  2 root root     3 Feb  2 01:00 srv
drwxr-xr-x  2 root root     3 Dec  9 20:15 sys
drwxrwxrwt  2 root root     3 Feb  4 10:52 tmp
drwxr-xr-x 11 root root   153 Feb  2 01:00 usr
drwxr-xr-x 11 root root   160 Feb  2 01:00 var
```