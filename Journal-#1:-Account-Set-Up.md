# Objective
* Setting up the repository and Student Wiki while getting familiar with writing journal entries and using docker

# Duration
* Estimated Duration: 1 hour
* Actual Duration: 1 hour

# Procedure
1. Submit issue in the Student Wiki repo - issues page.
2. Set up my Student Wiki Page and add in personal info.
3. Add links to my wiki and repo to [Student Wiki Page](https://github.com/bcb420-2022/Student_Wiki/wiki).
4. Download and install Docker Desktop.
5. Navigate to the directory on my system where I plan on keeping all the code for BCB420. 
6. Run ```docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2022``` in terminal.
7. Open a web browser to localhost:8787 and enter credentials. 

# Results
* My Student Wiki is successfully set up with multiple sections.
* The bcb420-base-image was successfully added to Docker Desktop and the container was running smoothly.
* After creating a notebook in my Docker Rstudio, I was able to find a newly created file in the folder that I set it to on my computer.

# Conclusion and Outlook
Working through this journal entry has been a good refresher on editing Wiki pages with HTML and a great introduction to Docker. I've learned that Docker is a powerful solution to reproducibility issues that frequently occur in bioinformatics pipelines due to changing versions and environments. I look forward to using Docker in my future research work.

# References
* https://bcb420-2022.github.io/General_course_prep/journal.html#outlook-for-the-next-tasks
