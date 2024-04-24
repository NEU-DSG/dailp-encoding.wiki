# Overview

This page describes audio uploaded by individual users through the DAILP site. For document audio recorded during DAILP-hosted Zoom sessions, see [Audio Data Process](https://github.com/NEU-DSG/dailp-encoding/wiki/Audio-Data-Process).

User Contributed Audio refers to individual word audio uploaded or recorded by users through the word pane on the DAILP site. This audio is uploaded to AWS S3 and several records are made in DAILP's database to record who contributed this audio and when.

# Contributing audio (recording and uploading)

Users on the DAILP site in the `Contributors` group may record or upload word audio. By default, user-contributed audio is not shown to readers (viewers of the site who are not signed in or who are signed in but do not have any roles). User-contributed audio must be marked to be shown to readers by a user in the `Editors` group. See [Curating Audio](https://github.com/NEU-DSG/dailp-encoding/wiki/Audio-Data-Process) below.

Audio can either be recorded in the browser with the user's microphone or uploaded from a file on their computer. Both processes begin by selecting a word (opening the word pane) and clicking `Edit` at the top right of the pane. The controls to upload or record audio should be visible in this word editing pane. If you do not have the option to upload audio, you may not have the correct groups tied to your account, and should contact a site administrator.

TODO: upload screenshots of upload and record UX

# Curating audio
Users with the `Editors` group are responsible for showing audio contributions to readers. When an editor selects a word (opening the word pane) and clicks `Edit` they will see the controls to curate word audio. Editors may listen to each available piece of audio for a word, and select which will be shown to readers. Multiple pronunciations for each word can be shown.

TODO: upload screenshots of audio curation UX
