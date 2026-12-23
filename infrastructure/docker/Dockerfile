# Attendance Portal (Node.js / Express) - ECS Fargate demo image
#
# Build from the repository root:
#   docker build -f infrastructure/docker/Dockerfile -t attendance-portal .
#
# This image contains only the Node.js web app. The facial-recognition service
# (Py-Scripts) is intentionally left out, and MongoDB runs as a sidecar container
# in the same ECS task, reachable at localhost:27017 (the address app.js expects).

FROM node:22-alpine

# NODE_OPTIONS: this app dates from 2021 and has un-awaited promises. Node >= 15 would exit
# the whole process on an unhandled rejection, which stops the ECS task. Log a warning instead.
ENV NODE_ENV=production \
    NODE_OPTIONS=--unhandled-rejections=warn

WORKDIR /app

# Install production dependencies first so this layer is cached between builds.
# --ignore-scripts skips install hooks, so the unused imagemin-jpegtran dependency does not
# try to download or compile a native jpegtran binary.
COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts \
    && npm cache clean --force

COPY . .

# Folders the app writes to at runtime. Their contents are excluded by .dockerignore.
# Py-Scripts/students exists only so api.creatXl() can write its (unused) export file;
# without it the un-awaited write fails on every class-details page view.
RUN mkdir -p XLS_FILES/absent XLS_FILES/attendance_sheet public/assets/uploads Py-Scripts/students \
    && chown -R node:node XLS_FILES public/assets/uploads Py-Scripts

USER node

EXPOSE 3000

# Run node directly. "npm start" uses nodemon, which is a dev file watcher.
CMD ["node", "app.js"]
