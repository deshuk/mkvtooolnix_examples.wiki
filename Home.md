Welcome to the mkvtooolnix_examples wiki!


1. Set default property

for %%a in (*.mkv) do mkvpropedit "%%~a" --edit track:s1 --set flag-default=0