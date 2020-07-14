Welcome to the mkvtooolnix_examples wiki!


1. Set default property

for %%a in (*.mkv) do mkvpropedit "%%~a" --edit track:s1 --set flag-default=0

2. Delete audio tracks (https://www.youtube.com/watch?v=3LCnU4aT-yM&feature=youtu.be)

set output_folder=\path\to\folder\with\mkvs
set mkvmerge=path\to\mkvkerge

REM for /r %%a in (*.mkv) do call mkvmerge -o %output_folder%\%%~na.mkv" paste_1 "%%a" paste_2

for /r %%a in (*.mkv) do call mkvmerge -o "%output_folder%\%%~na.mkv" --audio-tracks 1,4 --language 0:eng --default-track 0:yes --display-dimensions 0:1280x720 --language 1:rus --track-name ^"1:MVO ^(Paramount Comedy^)^" --language 4:eng --track-name 4:Original --default-track 4:yes --forced-track 4:yes --sub-charset 5:UTF-8 --language 5:rus --track-name 5:Notabenoid --sub-charset 6:UTF-8 --language 6:eng --track-name 6:SDH --default-track 6:no "%%a" --title 2 --track-order 0:0,0:1,0:4,0:5,0:6

