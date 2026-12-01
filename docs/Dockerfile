FROM node:latest
LABEL description="A demo Dockerfile for build Docsify."
WORKDIR /docs
RUN npm install -g docsify-cli@latest
EXPOSE 3000/tcp
ENTRYPOINT docsify serve .

# 构建镜像
# docker build -f Dockerfile -t docsify/demo .
# 运行docker镜像
# docker run -itp 3000:3000 --name=docsify -v $(pwd):/docs docsify/demo
