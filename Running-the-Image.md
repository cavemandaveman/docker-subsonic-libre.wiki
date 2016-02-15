## I just want to check it out
```
docker run -d --name subsonic-libre \
    -v /path/to/your/music/directory/:/var/music/:ro \
    -p 8080:8080 \
    cavemandaveman/subsonic-libre:latest
```
You can access the page at `http://<host-ip>:8080`

---

## I want to be able to keep my preferences even after restart/shutdown
#### The correct way
First, create a data only container:
```
docker run --name subsonic-libre-data \
    -v /var/subsonic/db/ \
    subsonic-libre:latest true
```
Then link the data container to the image:
```
docker run -d --name subsonic-libre \
    -volumes-from subsonic-data \
    -v /path/to/your/music/directory/:/var/music/:ro \
    -p 8080:8080 \
    cavemandaveman/subsonic-libre:latest
```
Learn more about managing/persisting your data with data-only containers [here].

#### The frowned upon way
Note: This will only work if you create a user/group on the host with UID/GID of 666.
```
docker run -d --name subsonic-libre \
    -v /path/where/you/want/to/save/data/:/var/subsonic/db/ \
    -v /path/to/your/music/directory/:/var/music/:ro \
    -p 8080:8080 \
    cavemandaveman/subsonic-libre:latest
```

---

## I already have Subsonic and want to use my current preferences/data
Follow the same instructions as the [frowned upon way], but replace `/path/where/you/want/to/save/data/` with `/current/directory/of/subsonic/db/`.



[here]: https://stackoverflow.com/questions/18496940/how-to-deal-with-persistent-storage-e-g-databases-in-docker
[frowned upon way]: https://github.com/cavemandaveman/docker-subsonic-libre/wiki/Running-the-Image#the-frowned-upon-way