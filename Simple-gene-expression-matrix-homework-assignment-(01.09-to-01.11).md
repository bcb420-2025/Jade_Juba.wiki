In this entry I will be documenting my progress through the [homework assignment](https://q.utoronto.ca/courses/378047/assignments/1440199) due on January 10th, in which we are to create a Docker image from the course base image, add a few packages, create a container from that image, code a basic gene expression matrix and calculate fold change for each gene, then push the Docker file and code to our github repo.

**Estimated duration:** 1 hour

**Actual duration:** 6 hours over a span of 3 days
***
#### Creating a custom image
On January 9th, I created a new image from the course base in CMD with the command `docker tag risserlin/bcb420-base-image:winter2025 jadejuba/homework-assignment-jan10`. After some time spent searching for how to add packages to a Docker image, I found I did not fully understand the steps people were suggesting on forums.

On January 11th, I returned to this task. In searching on this course's Quercus shell for instructions on how to install packages in a Docker image, I realized the problem might be because I didn't pull the course image the way that was shown in the pre-recorded lecture on Docker. To rectify this, I entered `docker run -e PASSWORD=changeit  -v C:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025`. I then navigated to `http://localhost:8787`, entered the username `rstudio` and password `changeit`, and found myself in an RStudio Server. I'm familiar with R and was confident that I could now complete the homework assignment.

In the terminal, I installed `DESeq2`, `pheatmap`, and `enrichplot` with the command `BiocManager::install("package_name", force=TRUE)`. I had to include `force=TRUE` to be able to install packages with versions greater than the current version of R. When prompted to update other packages, I chose not to.

#### Creating the code

1. Created a 5 x 10 matrix `gene_matrix` filled with random integers from 1 to 200
2. Named columns and rows as instructed
3. Created variables `cond_means` and `ctrl_means`, consisting of the means across conditions and controls for each of the 5 genes
4. Created variable `fold_changes`, which contains the value of `cond_means` divided by `ctrl_means`
5. Printed relevant information

#### Pushing files to github
I realized that the way I added packages to the container would not be reflected in a Dockerfile, so I created one, referencing Docker tutorials online to see how it needs to be structured. The Dockerfile generates an image from `risserlin/bcb420-base-image:winter2025` and installs `BioManager` and the other 3 packages which we needed to install. I generated an image from the Dockerfile, ran a container, opened it in `localhost:8787`, and confirmed that the packages I installed existed in the image. I pushed the Dockerfile and my RNotebook with my gene matrix code to github.
***
#### Conclusion
There were a lot of bumps in the road for this assignment. Having never worked with Docker before, I was confused on how the work that exists in my container could be exported into a file which could be sent to others (or pushed to git). I know how to install packages in the Rstudio Server associated with my container of the course image, and that's what I did at first, but I realized what I had to do was create a Dockerfile which can be used to make an image based on an existing image and add other things to it (e.g., packages). In-between each successful step I completed in Docker, there were hours of troubleshooting. I felt accomplished in successfully creating an image from that Dockerfile and seeing the packages had been added. I now feel more confident in my use of Docker, although I need to do a lot more reading on it for this course.