# Journal Entry: Account Set Up

Objective: Complete the account set up assignment
* I submitted a Github issue with my name and Github username. Professor Isserlin provided access to the BCB420-2024 organization and created this student repository.
* I created the student wiki, initial page, and this page to document work for this assignment. This was slightly confusing due to the course notes referencing the media wiki but otherwise simple.
* I watched the first week's prerecorded videos to review the course format and learn about Docker.
* I created a `BCB420` directory' and an `account_setup` directory within it. After opening Docker (already installed), I ran the following command in that directory (as I am using am M1 mac): `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2024-arm64`. Navigating to `localhost:8787` opened an Rstudio window (username: `rstudio` and password: `changeit`). I saved a small R hello world file in the `projects` directory and exited the Docker instance. The same file was saved within the `account_setup` directory.