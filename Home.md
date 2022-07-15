This contributing guide is a work in progress. Sections will be added as I have time to develop and expand the project.

# Converting a tune from paper to MusicXML from scratch

1. Scan the tune page to PDF with your phone camera via Google Drive
   or find a high quality image online and save it as a PDF.
2. Login to your MuseScore account and visit musescore.com/import
3. Rename the converted file back to the tune name and open it in MuseScore.
4. File > Score Properties to set up values. Use work title, work
   number, and composer.
5. Add > Text > Title/Composer/Lyricist. (Optional as this only
   affects MuseScore files and is not experted to MusicXML.)
6. Check that the notes were all scanned correctly by examining each
   line and making corrections as needed. If your scan was of high
   enough quality the conversion should have been perfect and you
   should have a treble and bass clef (instruments) with 2 voices
   each.
7. MuseScore shouldn't recognise all the voices independently, but
   OSDM will, so there should be no need to set up the instruments,
   etc. But we do like to default to the "Choir Aahs" as the most
   vocal sounding instrument. Right-click on each staff to manage
   properties including instruments. Use File > Parts to set up
   separate tracking for SATB voices within MuseScore (not required).
8. Delete the instrument names by right-clicking on each as we don't
   want to show them.
9. File > Export. Select "uncompressed MusicXML" then set the
   extension to ".musicxml" and save.
10. Copy file to public/tunes and then add an entry to src/tunelist.ts.

That should be the bare minimum required, and we can standardise on
some rules once we have a few more tunes in the list.
