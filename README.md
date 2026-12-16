# 1shan

I build small tools that help maintainers catch documentation errors and reproduce bugs. I’m exploring how coding agents find repository instructions and recover missing context across sessions.

## Selected contributions

### [《协议之外》 · Markdown reading index](https://github.com/JunyeZzzz/text/pull/39)

I wrote a dependency-free Python checker for an 11-story collection and [added it to CI](https://github.com/JunyeZzzz/text/pull/40). It checks links, titles, missing stories and duplicate entries.

A link can exist in the source and still be invisible to readers. I fixed two cases where the checker counted links inside [fenced examples](https://github.com/JunyeZzzz/text/pull/41) or [HTML comments](https://github.com/JunyeZzzz/text/pull/42). [See the passing run](https://github.com/JunyeZzzz/text/actions/runs/49931503802).

### [AI Shadowing · transcript compatibility](https://github.com/1shanLi/ai-shadowing/pull/1)

The subtitle importer calls `fetch()` and `list()`, but the declared minimum version of `youtube-transcript-api` provided neither method. I checked both release tags and raised the minimum from 0.6.2 to 1.0.0.
