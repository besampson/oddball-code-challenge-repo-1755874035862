# oddball-code-challenge-repo-1755874035862

# DevOps Challenge: Automated CI/CD Pipeline Creation and AWS Infrastructure Management

## Problem Description

At Oddball, we believe in automating everything. As a part of this challenge, we want you to create a Continuous Integration/Continuous Deployment (CI/CD) pipeline using GitHub Actions, and set up an AWS environment with services like ECS, S3, RDS, and Lambda. The end product should be a pipeline that automatically deploys a simple application to this environment when changes are pushed to the master branch.

## Requirements

1. Set up a GitHub Actions workflow that builds and tests a simple application (you can use a Hello World application for this challenge).
2. Create an AWS infrastructure using Terraform including services like ECS, S3, RDS, and Lambda.
3. Modify your GitHub Actions workflow to deploy the application to the created AWS infrastructure when changes are pushed to the master branch.
4. Write an Ansible playbook that can be used to replicate the environment.
5. Document all the steps and the final solution.

## Technical Specifications

- The programming language can be of your choice.
- Use GitHub Actions for setting up CI/CD pipeline.
- Use AWS services (ECS, S3, RDS, Lambda) for the environment setup.
- Use Terraform for Infrastructure as Code (IaC).
- Use Ansible for configuration management.

## Evaluation Criteria

- Successful creation of a CI/CD pipeline using GitHub Actions.
- Successful creation of AWS infrastructure using Terraform.
- Successful deployment of the application to AWS using the CI/CD pipeline.
- The quality, readability, and maintainability of your code.
- Proper usage of Ansible to replicate the environment.
- The quality and clarity of your documentation.

## Submission Instructions

- Fork this repository to your GitHub account.
- Check out to a new branch where you will implement the challenge, and commit your changes.
- Push the changes to your GitHub repository.
- Submit a link to your repository in the submission form.

**Starter Code**

We have provided some starter code files to help you get started:

- `main.tf` - Terraform file for AWS infrastructure setup. 
- `.github/workflows/main.yml` - GitHub Actions workflow file for CI/CD pipeline.
- `ansible-playbook.yml` - Ansible playbook file to replicate the environment.

Note: There may be some bugs in these starter files. It's your task to debug and fix these issues. Good luck!