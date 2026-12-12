# CPOC-2026

Storage for project assets and output.

## Folder structure

```
assets/            Source material (inputs)
  images/          Photos, graphics, logos
  video/           Video clips and footage
  audio/           Music, voice-over, sound effects
  fonts/           Typefaces
  documents/       Briefs, references, PDFs, spreadsheets
  raw/             Unedited / original files

output/            Finished or in-progress work (outputs)
  drafts/          Work in progress
  renders/         Rendered images and video
  exports/         Final files ready to share or publish
  reports/         Reports and summaries
```

Empty folders contain a `.gitkeep` file so Git keeps them; it can be deleted once the folder has files.

Note: GitHub rejects single files over 100 MB. For large video or audio, use Git LFS or external storage.
