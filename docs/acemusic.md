# ACE Music for Hermes

Install the source version of this media plugin and enable `acedatacloud-acemusic` in Hermes.

Sign in to [Applications](https://platform.acedata.cloud/console/applications) and open **General Application**. If the card is empty, choose **Create API Key**. Then copy the key from the card.

![API key in the General Application card](https://cdn.acedata.cloud/dvc3cg.jpg)

Save the raw key in the active Hermes profile as `ACEDATACLOUD_API_KEY`.

Invoke `acedatacloud_acemusic_generate` with a description in `prompt`, or set `custom` with `lyric`, `style` and `title`. Each submission is paid. The same tool supports MP3 import (`upload`), a one-track `cover` and a two-track `mashup`. Pass owned track IDs for reference generation.

Use `acedatacloud_acemusic_task` to query the same task ID until terminal. The independent Git plugin is generated from this service definition. [REST contract](https://github.com/AceDataCloud/ACEMusicAPI) · [中文](zh-CN/acemusic.md)

The asset upload tool imports an enabled MIDI, image or video type. Read the resulting asset ID and type on the original task, then pass both to v1.1 idea generation. Use the retrieve-assets tool for free single or paginated reads.
