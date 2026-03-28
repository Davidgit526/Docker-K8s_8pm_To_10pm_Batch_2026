FROM node:latest

WORKDIR /app

COPY . .

RUN yarn install

EXPOSE 3000

CMD ["node", "src/index.js"]


alpine and slim are two different base images for Node.js.

directly we are installing all the depencies in the final image, which can lead to a larger image size. By using a multi-stage build, we can install the dependencies in a separate builder stage and only copy the necessary files to the final image, resulting in a smaller image size.