This is a rename-aware version of difftool. You can use it just like a normal difftool, but use `git rdifftool` instead. It would first query Git for the rename status, and then wrap the diff tool itself with a script that would first rename all the files on the source side to match the destination side so that the dir diff tool would show the actual diff.

This tool should not be used as default, because it masks the fact that files are renamed. It should only be used if the user is already aware of the rename and simply wants a better way to visualize the diff across renames.

With how this tool is written, `git-rdifftool and `dirdiff-apply-renames` should to be in the same folder. It's best to clone this repository, and then only symlink `git-rdifftool` to a bin folder, as `dirdiff-apply-renames` does not need to be in PATH.
