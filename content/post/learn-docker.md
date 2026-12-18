---
title: "Learning Docker"
date: 2026-12-18T13:54:12-06:00
draft: false
description: "Learning about Docker"
categories: [Tutorial]
tags: [docker]
---

As I have stated before, I consider myself to be a life long learner.  The older I get the more I realize the more I do not know.  To that end I have been exploring various subjects on [Pluralsight](https://www.pluralsight.com) and one of the subjects that I started watching content on was [Docker](https://www.docker.com).  Docker has not been something I have really looked into much since I never saw an application in my current role.  We are too small a shop and don't do any software development, so I didn't think it was applicable to me.  But as I watched the content, I found the technology to be so interesting and I can see how containers have taken over the world.  I think it is one of those paradigm shifts in technology similar to what virtualization did.

I always find learning easier when I can apply what I am learning to my needs or solve a problem I have, but I wanted to start small and find something that wouldn't be to daunting and frustrate me.  I decided that I wanted to use Docker as a way to view web changes that I a make locally, rather than waiting until they get pushed out to the site.  After the big Microsoft outage that took down email for a day, I created a website that would show the current status of our systems, in a broad sense, so our employees would have a place to go and see if a system is down.  I setup the site to be hosted using an AWS S3 bucket and Cloudfront that I had learned previously by hosting my blog the same way.  While my blog using Hugo has Hugo server built into it, there is no built in way to view the status page locally before deploying it out.  I thought this would be a good project to try Docker with.

## Step 1

A simple one line commend would really do what I wanted if all I was looking to do was solve a problem and not learn.

```bash
docker run --rm -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:alpine
```

Open http://localhost:8080 on my local machine and there is the status page.

What each part does:
- `nginx:alpine` is the official nginx image on a small Alpine Linux base. Docker downloads it the first time.
- `-p 8080:80` sends port 8080 on my Mac to port 80 inside the container.
- `-v "$PWD":/usr/share/nginx/html:ro` mounts my current folder as nginx’s web root, read-only. When I edit a file, I just refresh the browser.
- `--rm` deletes the container when I stop it with Ctrl+C.

One of the things I learned from the Pluralsight training was that Docker images are like layers built one upon the other and one of the cool things you can do is utilize images that have already been built and that is what I did here.

## Step 2

Next I wanted to put my site html files into an image and serve the site up from that Docker image.  This is similar to what all the training does, creating an image with a "Hello World" website or such, I was just going to include my content, which is also pretty simple.

To build your own image you need a Dockerfile to tell Docker how to build the image.  The Dockerfile would only need two lines.

```
FROM nginx:alpine
COPY . /usr/share/nginx/html
```

The tells Docker to build from the nginx apline image that already exists.  Then it copies the contents of my local folder into the `/user/share/nginx/html  folder on the nginx image.

Then you would build and run the image using the following commands.

```
docker build -t status-page:preview .
docker run --rm -p 8080:80 status-page:preview
```

## Step 3

My next steps was the fact that I didn't want my Docker files to be saved in the same folder as the site files, I wanted them to be separate, since this was just a project for me and I didn't want to confuse anyone else to what the Docker files were in the repository.

My first thought was I just needed to modify the COPY command to change it from the local directory to the absolute path to where the files sit on my machine.  That did not work.  That’s when I learned about the build context. COPY can only read from the folder you hand to `docker build`, and that folder gets sent to the builder. Paths outside it don’t exist as far as the build is concerned.  A quick fix was a named context build.

```
FROM nginx:alpine
COPY --from=site . /usr/share/nginx/html
```

The my 'docker build' command becomes

```
docker build --build-context site=../../status-page -t status-page:preview .
```

The problem with this is my `docker build` command is getting kind of long and complex and will be hard to remember each time.  So that takes us to the next step.

## Step 4

This step uses Docker Compose to build the image.  In the same directory as our Docker Files, we create a `compose.yaml` file.

```YAML
services:
  status-page:
    build:
      context: .
      additional_contexts:
        site: ../../status-page
    image: status-page:preview
    ports:
      - "8080:80"
```

Now the build and run process becomes smaller and much easier to remember.

```
docker compose up --build   # build and run (Ctrl+C to stop)
docker compose up -d        # run in the background
docker compose down         # stop and remove it
```

## Docker commands

The Pluralsight videos also talked about some Docker commands that would help you see what was built.  Some of the commands that I used were the following.

```
docker images status-page              # how big is it?
docker history status-page:preview     # the layers, including my COPY
docker compose exec status-page sh     # a shell inside the running container
```

## Conclusions

I am sure this is not the end of my Docker learning or where I will be using Docker.  Once you learn a new technology and see the benefits, you start to see places where it can make a difference and fit into your workflow.  I look forward to working with it more and maybe even learning about Docker Swarm and possibly about Kubernetes.
