docker compose up --build -d     # build the image and start the container in the background
docker compose ps                # check it's running
docker compose logs -f           # watch the logs (Ctrl+C to stop watching)
docker compose down              # stop and remove the container

**Plain Docker**

docker build -t mcp-server .                               # build the image
docker run -d --name mcp-server -p 8000:8000 mcp-server    # start a container
docker ps                                                  # check it's running
docker logs -f mcp-server                                  # watch the logs
docker stop mcp-server && docker rm mcp-server             # stop and remove it
