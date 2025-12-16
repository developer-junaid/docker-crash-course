# set the base image to create the image for react app
FROM node:20-alpine

# create a user with permisssions to run the application
# -S -> create a system user
# -G -> add the user to the group
# This is done to avoid running the application as root user which is not recommended
# If the app is run as root, any vulnerabilities in the application can be exploited to gain access to the system.
RUN addgroup app && adduser -S -G app app

# set the user to run the application
USER app 

# set the working directory to /app
WORKDIR /app 

# copy package.json and package-lock.json to the working directory
# This is done before copying the rest of the files to take advantage of caching.
# If the package.json and package-lock.json haven't changed, the docker build process will skip the installation of dependencies and will use cached dependencies.
COPY package*.json ./

# sometimes the ownership of the files in the working directory is changed to root and thus the app can't access the files and throws an error -> EACCESS: permission denied
# to avoid this, change the ownership of the files to the root user
USER root

# change the ownership of the /app directory to the app user
# chown -R <user>:<group> <directory>
# chwon command changes the user and/or group ownership of the specified files and directories.
RUN chown -R app:app .

# change the user back to the app user
USER app

# install the dependencies
RUN npm install

# copy the rest of the files to the working directory
COPY . .

# expose port 5173 to tell the Docker that the container listens on the specified port at runtime
EXPOSE 5173

# command to run the application
CMD npm run dev