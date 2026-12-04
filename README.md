# Evidence files for ThinkFlowLab/OpenDirector#664 (video blockout)

This branch holds no code. It carries the files of the pull request's evidence that cannot be attached to a pull request
comment (GitHub's attachment upload through the CLI takes images and video only): the full layout files the tool wrote,
the full JSON receipts of every run, and checksums.

One folder per reviewed head (the newest is the one the pull request body describes):

- `28409318/`: `receipts/rate-bcc6e7af-vs-28409318.json`, the rate and constant-rate decision both heads make on every evidence
  clip (identical); all other evidence for that head is in `bcc6e7af/`.
- `bcc6e7af/`: every run of the pull request body on that head, same layout as `6f094aee/` below, plus
  `receipts/cli-terminal.txt`; `receipts/from-6f094aee/` holds the regeneration, motion and chat-turn records, which were made
  on 6f094aee and not rerun.
- `8f625ec2/`: the frame-rate fix only. `receipts/rate-39746682-vs-8f625ec2.json` gives the rate both heads measure on every
  evidence clip; `run-park-mkv.json`, `tool-task-park-mkv.json` and `layouts/park-mkv-layout.json` are the park clip remuxed
  into Matroska (1 ms timestamps) run on real services. All other evidence is in `39746682/`.
- `39746682/`: same layout as below. `receipts/from-6f094aee/` holds the regeneration, motion and chat-turn records, which were made on 6f094aee and not rerun on 39746682.

- `6f094aee/layouts/`: the layout file of each successful run, exactly as stored in the project (`<run>-layout.json`).
- `6f094aee/receipts/`: run summaries (`run-*`), stored tool-task records (`tool-task-*`), measurements (`metrics-*`,
  `motion-*`, `sam3/`), regeneration records (`regen-*`), memory readings (`rss-*`), the model configurations before and
  after the settings form (`model-configs-*`), the agent-tool, CLI and chat-turn records, and the CLI terminal transcript.
  The home directory is written as `~`; nothing else is changed.
- `6f094aee/SHA256SUMS-files.txt`: SHA-256 of every file under `layouts/` and `receipts/`.
- `6f094aee/SHA256SUMS-attachments.txt`: SHA-256 of every video and image attached to the pull request for that head,
  under the file names used in the pull request body.

Each layout belongs to the output video of the same run; the pull request body's table gives the pairs.
