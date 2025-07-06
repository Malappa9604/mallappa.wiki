consists of the static booloader,executable,and files required to boot the Linux os.
contains device files to facilitate access to every hardware device 



[03/07, 12:54 pm] +91 99720 63585: import (### 
	"fmt"
	"log"
	"net/http"
)
func main() {
	http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
		switch r.URL.Path {
		case "/hello":
			fmt.Fprintf(w, "Hello, World!")
		case "/name":
			fmt.Fprintf(w, "TENET")
		case "/RegNumber":
			fmt.Fprintf(w, "Cat")
		case "/Department":
			fmt.Fprintf(w, "Chess")
		case "/Color":
			fmt.Fprintf(w, "Black")
		default:
			http.NotFound(w, r)
		}
	})

	fmt.Printf("Server running (port=8080), route: [http://localhost:8080/hello\n](http://localhost:8080/hello/n)")
	if err := http.ListenAndServe(":8080", nil); err != nil {
		log.Fatal(err)
	}}
[03/07, 1:09 pm] +91 99720 63585: 1)docker pull nginx 
2)docker run -idt nginx
 3)docker ps
4)docker build. -t Docker_Username/filename
5)Rename the current Docker file as Dockerfile-old
6)Create a New docker file as Dockerfile
Paste the Following code in the Dockefile which you've Created

FROM golang:1.16-buster AS builder

WORKDIR /app

COPY go.* ./

RUN go mod download

[04/07, 12:08 pm] +91 99720 63585: Go to docker hub & login 

docker pull hello-world
docker images
docker run hello-world 

Search "busybox" in Docker Hub 

docker pull busybox:1.32.0
docker images 
docker run busybox:latest
[04/07, 1:16 pm] +91 99720 63585: docker pull elmsln/haxcms
docker run -p 80:80 elmsln/haxcms
[04/07, 2:33 pm] +91 99720 63585: docker network create --driver overlayer vote 

docker network ls

docker node ls

docker service create --network vote --name voteapp --replicas 6 -p 8080:80 docker/example-voting-app-vote


docker service ls 

docker service ps voteapp 


Loginto Ngrok 

docker run --name supergrok -d jpetazzo/supergrok 

docker logs supergrok

docker run --net host -ti jpetazzo/ngrok https 10.0.3.5:8000


docker service create --name redis --network vote redis 

docker service ls 


docker run --net host -ti jpetazzo/ngrok https 10.0.3.3:8000

Pipeline
A set of automated steps to bulls, test, and deploy code. It defines the flow from code commit to production deployment, often consisting of multiple stages (build test Cepicy)

Docker Hub
A coud-based registry service by Docker where users can find, share, store, and manage Docker container Images

Node 2* last ngrok
[10.0.3.5](http://10.0.3.5:8000/)
COPY
[(No Title)](https://www.facebook.com/?hl=en)