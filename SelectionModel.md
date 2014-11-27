# Notes on MultipleSelectionModel

SelectedIndices (*In*) / SelectedItems (*It*): self-update on changes to backing list is different

- permutated: 

      *In* = typically all values changed -> replaced

      *It* = permutated 

- added: 

      *In* = unchanged above, value increased below -> replaced (maybe updated?)

      *It* = unchanged
- removed:

      *In* = unchanged above, removed at, value decreased below -> removed/replaced

      *It* = removed at, unchanged all others
- single replaced (== set):

      *In* = unchanged

      *It* = replaced
- block replaced:

      *In* = (?) removed (?)

      *It* = (?) 
- updated:

      *In* = unchanged

      *It* = updated

