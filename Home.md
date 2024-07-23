Welcome to the StartDockerDesktop wiki!

ERROR
\\.\pipe\docker


run .bat file like this b4 run DockerDesktop

`net stop docker`

`cd "C:\Program Files\Docker\Docker\resources\"`

`.\dockerd.exe --unregister-service`

`.\dockerd.exe -G docker-users --config-file C:\Users\xxxx\.docker\daemon.json --register-service`

`wsl`


reference 
https://blog.jermdavis.dev/posts/2022/fix-broken-pipe-docker-engine-windows