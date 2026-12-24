# moore-tutoring-study-spark
Study Spark landing page for Moore Tutoring

## Deploy on Render

Create or update a Render Blueprint from this repository. The included
`render.yaml` configures a Docker Web Service using `./Dockerfile`; this avoids
Render trying to build the static site as a Rust project. The Docker container
serves `index.html` on Render's `PORT`.
