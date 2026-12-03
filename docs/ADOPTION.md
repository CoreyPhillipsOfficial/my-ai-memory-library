# Adoption signals for maintainers

Use GitHub's own counts. This project does not add analytics scripts, a hosted service, or telemetry to anyone's private library.

- **Stars:** Check the repository's Star count for a public signal of interest. A star is optional and does not mean someone installed or uses the template.
- **Traffic:** Open **Insights → Traffic** to see views, unique visitors, clones, referring sites, and popular content. GitHub keeps this view for the latest 14 days, so record totals periodically if you need a longer trend. [GitHub's traffic guide](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository/viewing-traffic-to-a-repository) explains its limits.
- **Release downloads:** The named `my-ai-memory-library.zip` asset on each release has a `download_count` in [GitHub's release API](https://docs.github.com/en/rest/releases/releases). GitHub's automatically generated source archives are available for convenience, but use the named asset when you want a count. Downloads do not prove setup or active use.
- **Template copies:** GitHub does not give this repository a reliable aggregate count of repositories made with **Use this template**. A generated repository can be private, and its owner has no reason to disclose it. Do not infer adoption from forks or attempt to enumerate users. Invite voluntary feedback in Issues when someone wants to share an experience.

Read these as separate signals. None identifies a person who made a private knowledge library, and none measures retained users. Avoid tracking pixels, required registration, callbacks from generated repositories, or a request to make libraries public.
