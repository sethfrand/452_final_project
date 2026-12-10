# 452_final_project

This project was an effort to remember the things that I have learned in college. It is a way to review what I learned by having spaced reviews. The information was pulled from Canvas using the Canvas api and Codex, it is running on my home server and is accessed via Tailscale. It runs as a docker container. 


## What I learned

One of the things I learned the most was how messy data cleaning can be, I spent most of my time cleaning the data that I was going to be uploading. I also learned some of the difficulties of running a server. I learned that using MongoDB is really helpful when you don't know the structure of your data very well, its very versatile. 

# AI integration

This project has an API call to OpenAI as well as access to an open model to formulate questions and grade your responses. 

## Why

I thought that this would be a good way to review what I have learned and not just learn something for a class, an assignment or a test. 

## failover strategy

In order to scale this, I would need to attach it to my domain instead of only allow access via Tailscale. I would also need to buy more RAM so that the local model could be utilized by more requests. 
