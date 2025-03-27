## Background

The [R Dev Container](https://github.com/r-devel/r-dev-env) provides a containerised development environment for editing and compiling the R source code.
This is especially helpful for new or ad-hoc contributors to base R, as they can save the time and trouble of setting up their own system to build R and focus on code/documentation development.

The current container uses the VSCode IDE and is designed to be used on GitHub Codespaces or as a Gitpod Workspace (via a GitHub, GitLab, or Bitbucket account), so that people can work in the dev environment through their browser. 
It is possible to use the container with a local installation of VS Code via Docker Desktop, but this is currently only recommended for Linux users.

This project aims to make the container useful for a wider range of contributors, by modifying the container to support debugging compiled code and updating the build process so that the container can be used locally by macOS and Windows users. Improved support for local use will provide the foundation to use the container with alternative IDEs, including Positron.

## Related work

The R Dev Container was first developed for GitHub Codespaces under the [Containerized Development Environments for R](https://github.com/rstats-gsoc/gsoc2023/wiki/Containerized-Development-Environments-for-R) Google Summer of Code (GSoC) project in 2023. 
The follow-on project [Enhancing the R Dev Container](https://github.com/rstats-gsoc/gsoc2024/wiki/Enhancing-the-R-Dev-Container/) adapted the container to work on Gitpod, as well as implementing a number of enhancements such as using an HTTP graphics device, adding helper scripts to work with multiple builds of R and extending the documentation.

See the project reports from [2023](https://startrooper08.github.io/GSoC_Learnings/) and [2024](https://startrooper08.github.io/gsoc24-weekly-report/reports/week_12/) for more detail.

## Details of your coding project

There are three improvements we would like to prioritise for this GSoC project:

1. Modifying the container configuration to enable debugging with LLDB ([issue #96](https://github.com/r-devel/r-dev-env/issues/196)).
2. Modify the build process and the container configuration so that local use is practical at least on macOS and preferably also on Windows. (For macOS will require fixing issues [#112](https://github.com/r-devel/r-dev-env/issues/112) and [#176](https://github.com/r-devel/r-dev-env/issues/176))
3. Adjust the container to work in the Positron IDE. This may be used locally or via SSH with [DevPod](https://devpod.sh).

Further enhancements could be worked on during the project, such as reducing the image size, which may be more important for local setup.

All aspects would involve updating the [Markdown-based documentation](https://contributor.r-project.org/r-dev-env/) to reflect the new functionality.

## Expected impact

The R Dev Container has proved a useful tool for novice contributors, especially at R Dev Days when people want to get up and running quickly. However, the lack of support for C debugging means that the Dev Container can only be recommended for working on R code and documentation, while a large proportion of base R is written in C.

When people are working in remote or low resource environments, running the container on GitHub Codespaces or as a GitLab Workspace may not be practical. Improving the local setup for macOS and Windows users will mean that local use can be recommended as a viable option in general and may even be attractive for experienced contributors that would prefer to use an isolated dev environment.

While RStudio is still perhaps the most widely used IDE for R, we are prioritising Positron as a familiar IDE that supports C debugging. This may lay the foundation for using the container with other IDEs that support R and C such as CLion and Emacs.

## Mentors

Contributors, please contact mentors below after completing at least one
of the tests below.

 - EVALUATING MENTOR: Heather Turner <heather.turner@r-project.org> chairs the R Contribution Working Group and is an author of several CRAN packages, notably the statistical modelling packages gnm, BradleyTerry2 and PlackettLuce. She was a GSoC co-mentor in 2021-2024.
 - Iain Emsley <iain.emsley@warwick.ac.uk> is a Research Software Engineer who works with containers, infrastructure and uses R in teaching. He was a GSoC co-mentor in 2024.
 - Atharva Shirdhankar <atharvshk458@gmail.com> was the GSoC contributor on the related GSoC projects in 2023 and 2024.


## Tests

Contributors, please do one or more of the following tests before
contacting the mentors above.

- Easy: Go to the [R Dev Container](https://github.com/r-devel/r-dev-env) repository and start the GitHub Codespace by clicking on the "Code" drop-down menu, clicking the "Codespaces"" tab and selecting "Create codespace on main". It will take several minutes to set up the codespace. Open a new file with a .R extension and click "R (not attached)" in the VS Code footer to attach to an active R terminal. Write a simple line of R code in your R script and run it. Take a screenshot of your R session.
- Medium: Follow the instructions in the [Building R](https://contributor.r-project.org/r-dev-env/tutorials/building_r/) section of the R Dev Container README to build R from a checkout of the R Subversion repository, **adapting step 2 to checkout revision number 86123**. Create a bash script that combines all these steps and takes the Subversion revision number as an argument or option, to build R from a checkout of a specific revision. Take screenshots that show you using the script in the dev container to build R version 86122 - when you start R, it should show the message "R Under development (unstable) (2024-03-14 r86122)". Use multiple screenshots so that we can first see R version 86123 running in VS Code, then see you calling the script with the relevant option or argument, then see (some of) the output it generates, and finally R version 86122 running in VS Code.
- Hard: Follow the instructions in the [Contributing to docs](https://contributor.r-project.org/r-dev-env/contributor_guide/contributing_to_docs/) to compile the documentation locally. Find a small thing that needs improving in the documentation. There are some open issues that could be used as inspiration: [#44](https://github.com/r-devel/r-dev-env/issues/44), [#86](https://github.com/r-devel/r-dev-env/issues/86), [#191](https://github.com/r-devel/r-dev-env/issues/191). Edit the documentation accordingly and preview your changes. Take a screenshot to show the revised documentation on your computer. Commit your changes and open a pull request for review.
- Hard: Install [DevPod](https://devpod.sh/docs/getting-started/install) and [Docker Desktop](https://docs.docker.com/desktop/) on your computer. Using the DevPod documentation as a guide, create a workspace from the R Dev Container [GitHub repo](https://github.com/r-devel/r-dev-env) using Docker Desktop as the "provider" and Positron as the IDE (you will need to install [Positron](https://positron.posit.co)) if you don't yet have it. Take a screenshot of the information messages shown when creating the workspace - depending on your operating system, you may get some warnings and errors. Despite this, a Docker container should be created - try connecting to the container and working through the [Running R](https://contributor.r-project.org/r-dev-env/tutorials/running_r/) tutorial that was written for VS Code. What works and what doesn't? Write notes on your experience using the R Dev Container this way: What needs to be fixed? Can you already suggest improvements to be made?

## Solutions of tests

Contributors, please post a link to your test results here.
- EXAMPLE CONTRIBUTOR 1 NAME, LINK TO GITHUB PROFILE, LINK TO TEST
  RESULTS.

1. Mayank Yadav, [Github](https://github.com/Mayank85Y), [Easy](https://github.com/Mayank85Y/RefiningRDev_Test/tree/main/Easytest), [Medium](https://github.com/Mayank85Y/RefiningRDev_Test/tree/main/MediumTest),[Hard test1](https://github.com/Mayank85Y/RefiningRDev_Test/tree/main/HardTest1) ,[Hard test2](https://github.com/Mayank85Y/RefiningRDev_Test/tree/main/HardTest2)

2. Afraaz Ali [GITHUB](https://github.com/afraazali001/), [TEST RESULT](https://github.com/afraazali001/R-DEVEL-TEST-RESULTS)

3. Tanmay Gupta, ⠀⠀ [Github](https://github.com/savsch), ⠀⠀ [Easy](https://savsch.github.io/refining-r-dev-container-tests/easy/) ⠀ [Medium](https://savsch.github.io/refining-r-dev-container-tests/medium/) ⠀ [Hard1](https://savsch.github.io/refining-r-dev-container-tests/hard1/) ⠀ [Hard2](https://savsch.github.io/refining-r-dev-container-tests/hard2/)

4. Avinab Neogy [Github](https://github.com/avinabneogy23), [Easy](https://github.com/avinabneogy23/r-dev-env-test/blob/main/Easy%20Test/easy_test_readme.md), [Medium](https://github.com/avinabneogy23/r-dev-env-test/blob/main/Medium%20Test/medium_test_readme.md), [Hard 1](https://github.com/avinabneogy23/r-dev-env-test/tree/main/Hard%20Test%201) [Link](https://github.com/r-devel/r-dev-env/pull/203),[Link](https://github.com/r-devel/r-dev-env/pull/206) to PR, [Hard 2](https://github.com/avinabneogy23/r-dev-env-test/blob/main/Hard%20Test%202/hard_test_2_readme.md)

5. Vedant Damedhar [Github](https://github.com/IVedantD), [Easy](https://github.com/IVedantD/Refining_R_dev_test-/tree/main/EasyTest), 
[Medium](https://github.com/IVedantD/Refining_R_dev_test-/tree/main/MediumTest), 
[Hard](https://github.com/IVedantD/Refining_R_dev_test-/tree/main/HardTest)