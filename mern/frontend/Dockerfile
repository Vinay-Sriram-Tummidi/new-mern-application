#use the officail image as Docker image
FROM node:18-alpine

#set the Working Directory
WORKDIR /app

COPY package.json package-lock.json ./

#Run the command inside image file system
RUN npm install

# Telling my container that my app will listen on this Port
EXPOSE 5173

COPY . .

CMD ["npm","run","dev"]