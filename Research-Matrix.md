Research of the Matrix client libraries

- matrix-python-sdk
  - :-1: not maintained as labelled on the front page
- matrix-api-async
  - :-1: no release since 2018
- [matrix-nio](https://github.com/poljar/matrix-nio)
  - :+1: maintained
  - :+1: recommended by the official matrix-python-sdk
  - :+1: asyncio enabled
  - :+1: [many projects use it](https://matrix-nio.readthedocs.io/en/latest/examples.html#projects-built-with-nio)
- [simple-matrix-bot-lib](https://github.com/i10b/simplematrixbotlib)
  - :+1: maintained
  - :-1: not designed to fit into an existing asyncio runner, seems to expect the user to start the process with `bot.run()`
- [mautrix-python](https://github.com/mautrix/python)
  - :+1: maintained
  - :+1: asyncio-based
  - :-1: no user docs, only API generated docs

:arrow_forward: Choosing [matrix-nio](https://github.com/poljar/matrix-nio)