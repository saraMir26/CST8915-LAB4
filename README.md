# CST8915 – Lab 4 - Sara Mirzaei
**Docker & Docker Compose**


#  Demo Video 

**YouTube Link:**  
https://youtu.be/hfVxw3TCn8U

---

#  Reflection Questions

## 1️⃣ What are the main differences between a Docker image and a Docker container?

A Docker image is a read-only template that contains the application code, runtime, libraries, and dependencies required to run an application.
It serves as a blueprint for creating containers. A Docker container, on the other hand, is a running instance of an image. Containers are lightweight,
isolated environments that include a writable layer on top of the image, allowing them to execute processes independently while sharing the underlying image layers.

## 2️⃣ Explain how Docker's layered architecture improves efficiency.

Docker uses a layered filesystem where each instruction in a Dockerfile creates a new read-only layer. These layers are cached and reused across images when
possible. This improves efficiency because unchanged layers do not need to be rebuilt or re-downloaded, reducing build time and storage usage. Multiple containers
can also share the same image layers, minimizing duplication and improving system performance.

## 3️⃣ Why does each container get its own writable layer?

Each container receives its own writable layer to ensure isolation and independence. While containers share the underlying read-only image layers, any modifications 
(such as file changes or new data) are stored only in that container’s writable layer. This prevents containers from affecting one another and allows multiple containers
to run from the same image without conflicts.

## 4️⃣ What are the benefits of using Docker Compose over running containers individually?

Docker Compose simplifies the management of multi-container applications by allowing services, networks, and volumes to be defined in a single YAML file. Instead of 
manually starting and configuring each container, Compose enables launching the entire application stack with one command. It improves reproducibility, reduces configuration
errors, and makes scaling services easier. Compose is especially useful when containers depend on one another, such as a web application connected to a database or Redis service.

---

