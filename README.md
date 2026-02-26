DevOps Node.js CI/CD Project 🚀
Overview

This project demonstrates a full DevOps workflow using:

GitHub – source code management

Docker – containerized Node.js application

Jenkins – CI/CD automation

Docker Hub – storing and sharing Docker images

With this setup, every push to GitHub automatically triggers Jenkins to:

Pull the latest code

Build a Docker image

Push the image to Docker Hub

Project Structure

devops-project/
│
├── Dockerfile        # Docker instructions for Node.js app
├── app.js            # Node.js application
├── package.json      # Node.js dependencies
├── package-lock.json # Lock file for npm
└── node_modules/     # Installed packages

CI/CD Pipeline
Pipeline Stages

Pull Code from GitHub

Jenkins pulls the latest code from main branch.

Build Docker Image

Jenkins builds a Docker image from the Dockerfile.

Image tagged as: tushartatke7/devops-app:latest

Push Docker Image to Docker Hub

Jenkins logs in using Docker Hub credentials

Image is pushed automatically to Docker Hub repository

Pipeline Script (Jenkinsfile)
pipeline {
    agent any
    stages {
        stage('Pull Code from GitHub') {
            steps {
                git branch: 'main', url: 'https://github.com/tushartatke7-art/devops-project.git'
            }
        }
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t tushartatke7/devops-app:latest .'
                }
            }
        }
        stage('Push Docker Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-hub-cred', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                    echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                    docker push tushartatke7/devops-app:latest
                    '''
                }
            }
        }
    }
}

Run Docker Image Locally
docker pull tushartatke7/devops-app:latest
docker run -p 3000:3000 tushartatke7/devops-app:latest
