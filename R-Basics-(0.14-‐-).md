This journal entry will document my progress through the [R Basics](https://bcb420-2025.github.io/R_basics/) book, which is Unit 2 of the introductory material for this course. My entry will be partitioned by unit chapter.

**Estimated time:** 6 hours

***

## 2.1: Installing R and RStudio

I already have R, RStudio, and Docker installed, but I still have confused about Docker and I don't think the way I've been creating images and containers from the course base has been entirely correct, so that's the section I'll be focusing on.

Definitions, in my own words, as I understand them:
* **Container:** like a package in which software, everything you do with it, and everything you used to do it with is bundled, so it can be shared with others and they can see what you've done without having to make any extra installations or updates. You can do your work in the container to ensure it includes everything you need.
* **Image:** instructions to create a container, including what software and packages the container will include. You can't do your work in an image, but you can make a container out of it and do your work there.
* **Volume:** stores the data from a container so it is not lost when the container is closed.

To create a container based on the course base, I entered the following command into CMD: `docker run -e PASSWORD=changeit --rm -v "C:\Users\jadej\OneDrive - University of Toronto\BCB420\code":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025`. The past times I've entered this command, I was confused about what each portion did, and I didn't map a directory on my computer (I chose to do my OneDrive folder as I've always kept all my course work in OneDrive) to the container directory `/home/rstudio/projects`. Therefore, when I did the first homework assignment, I couldn't access the file I made using RStudio in Docker and had to copy the contents to a new file on my computer. To test if this issue was rectified, I made a file in the Docker RStudio Server and was able to see it in the directory I mapped the container to.

![01_test_file](https://github.com/user-attachments/assets/29563ada-db0a-4e7e-af14-1763ccf080ce)

### 2.11.1 Exercise

I created a new Notebook and installed seqinr. 