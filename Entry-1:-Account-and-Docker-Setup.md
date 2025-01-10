## Account Setup
* Submitted an issue to [Student Wiki repo - issues](https://github.com/bcb420-2025/Student-Wiki/issues)
* Added to the BCB420 repository: [Link to my repository](https://github.com/bcb420-2025/Chloe_Calica)
* Setup my Student Wiki Page: [Home page of my wiki](https://github.com/bcb420-2025/Chloe_Calica/wiki)
* Added links to my wiki and repo in the [Student Wiki Page](https://github.com/bcb420-2025/Student-wiki/wiki/BCB420--2025-Student-Wiki)

## Docker Setup
* Created an account in Docker using my github account
* Downloaded `Docker Desktop for Windows - x86_64`
* Followed installation instruction, then was prompted to restart my computer
* Upon opening my computer, I was also prompted to download `.NET 9.0 Desktop Runtime (v9.0.0) - Windows x64` as it sais that I needed this to run Docker Desktop
* Opening Docker Desktop for the first time:
![Docker opened for the first time](https://github.com/user-attachments/assets/5d733d20-e8f5-4fad-bb50-19b811b5cb3c)

### Creating a new image and container from the BCB420 Dockerfile
* Connected the Windows Powershell in my computer as the terminal in Docker
* Using Powershell, I created a directory to store all my code: `C:\Users\chloe\Desktop\bcb420_code`
* Navigated to that directory and entered the following command:
```{r, eval=FALSE}
docker run -e PASSWORD=changeit --rm \ 
  -v ${PWD}:/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2025
```
* Docker after successfully creating the container:
![Docker Container with BCB420 Image](https://github.com/user-attachments/assets/3d734e39-aec3-4ccd-9d8a-48ea843519aa)
* Opened `localhost:8787` in my web browser:
![localhost:8787](https://github.com/user-attachments/assets/a713d305-ce48-49db-bce2-3416aaf47b00)
* Signed in to RStudio with: 
  * username: rstudio
  * password: changeit
  * Can change password by specifying the parameter of `-e PASSWORD=changeit` in the above docker command


