## Welcome to the ASoul-Comment wiki!

This program serves for three main purposes:

### Comment Fetching:

Run the following code to get started on fetching the comment from `bilibili`.
```bash
python3 main.py --fetch
```

You'll notice that a new `storage.db` is created at the root dir for the project.

If you need to update the database, for example, sometime later, simply run:
```bash
python3 main.py --update
```

However, to save time, the following command will not fetch all data from `bilibili`, which should follow rules defined in `tools/fetch.py`

If you have the time to update all comments, run this:
```bash
python3 main.py --update-all
```

### API server:

We created a API server using `uvicorn` and `FastAPI` for the static web server for this project, which could be seen [here](https://asoul-au.live/)

To run that server, run this:

```bash
python3 main.py --start-server
```

This would run a server using `uvicorn` and by default runs at `127.0.0.1:8000`

Customization is on the road, but not available ...yet, you can adjust it in the `main.py` or `server/server.py` file as you wanted.

### Develop options:

Currently we are still working on a `NLP study` that would enable us to better filter comments, stay tuned for that(LOL)