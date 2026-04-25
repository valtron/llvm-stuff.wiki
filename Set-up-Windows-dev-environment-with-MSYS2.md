# MSYS2

**Note:** `$VARS` refer to strings you should substitute yourself. E.g. `$DEV` -> `D:/dev`

1. Download from [`https://msys2.org`](https://msys2.org)
2. Install into `$DEV/msys2`
3. Run `$DEV/msys2_shell.cmd`
4. Run `pacman -Syuu`
5. Close the shell; reopen it, and run `pacman -Syuu` again, just in case :p

# Pacman

`pacman` is the package manager bundled with msys. Use it to install useful things
like gcc, flex, bison, git. The commands are pretty cryptic, so use the
[Pacman/Rosetta](https://wiki.archlinux.org/index.php/Pacman/Rosetta).

# Set up `$PATH`

* Open "Environment Variables > System Variables > Path"
* At the end, add `$DEV/msys2/usr/bin`

# Set up `$HOME`

By default, msys will use `$DEV/msys2/home` as your home folder.
If you want to use your existing home folder, set a `$HOME` env variable:

* Under "Environment Variables > User variables", add `HOME` -> `%USERPROFILE%`

Then edit `$DEV/msys2/etc/nsswitch.conf` to set `db_home: /%H`.

Also, SSH insists on using MSYS' `/home`, but you can get around that by [adding this line to `/etc/fstab`](http://superuser.com/questions/809974/msys2-home-folder-show/1016217#1016217):

```
C:/Users /home ntfs binary,noacl,auto 1 1
```

# SSH

To protect yourself from [things like this](https://blog.filippo.io/ssh-whoami-filippo-io), you should use a different SSH key for every service, and stop SSH from trying every possible authentication method when connecting to a host.

`~/.ssh/config` should look like this:

```
# For every service, create a new keypair:
# $ ssh-keygen -f ~/.ssh/id/service-name -t ed25519
# And add one of these blocks:
Host service-name # alias; to connect, do `ssh service-name`
	User your_username
	# If you make service-name the URL, you can omit this
	HostName service.url.com
	PubkeyAuthentication yes
	IdentityFile ~/.ssh/id/service-name

# This stops SSH trying to authenticate to unknown hosts using every key it knows about
Host *
	PubkeyAuthentication no
	IdentitiesOnly yes
```

# Git

1. Open an msys shell
2. Run `pacman -S git`
3. If you want to use `git gui`/`gitk`,
    1. Run `pacman -S mingw-w64-x86_64-tk`
    2. Add `$DEV/msys2/mingw64/bin` to `$PATH`

## Better Git defaults

Pull should rebase by default:
```
git config --global --add pull.rebase true
```
`push --force` should fail if remote is different than expected:
```
git config --global --add push.forceWithLease true
```
Probably redundant because of `pull.rebase`, but make extra sure you it doesn't automatically create merges:
```
git config --global --add pull.ff only
```
Use 3-way merge style markers for conflicts:
```
git config --global merge.conflictstyle zdiff3
```

## Problems with `git gui`

You might get [this problem with `git gui`](https://sourceforge.net/p/msys2/discussion/general/thread/1bf2e8a6/); to fix, add env var `GIT_GUI_LIB_DIR` -> `$DEV/msys2/usr/share/git-gui/lib`.

## Git Autocomplete

Add this to the bottom of `~/.bashrc`:

```
source /usr/share/git/completion/git-completion.bash
```

## Better conflict presentation

Create `$DEV/twocol.py`:
```python
import sys
import subprocess
from pathlib import Path

def main(*args: str) -> int:
	if len(args) != 6:
		print("got args", args)
		print("usage: mymerge.py basef oursf theirsf baser oursr theirsr", file = sys.stderr)
		return 2
	base, ours, theirs, b, o, t = args
	merged, rc = run_merge(base, ours, theirs)
	result = transform(merged, b, o, t)
	Path(ours).write_text(result)
	return 1 if rc != 0 else 0

def run_merge(base: str, ours: str, theirs: str) -> tuple[object, int]:
	p = subprocess.run(
		['git', 'merge-file', '-p', '--diff3', ours, base, theirs],
		capture_output = True,
		text = True,
	)
	return p.stdout, p.returncode

def transform(text: str, base: str, ours: str, theirs: str) -> str:
	lines = text.splitlines(keepends = True)
	out = []
	i = 0
	while i < len(lines):
		line = lines[i]
		if not line.startswith('<<<<<<<'):
			out.append(line)
			i += 1
			continue
		# ours section
		i += 1
		ours_lines = []
		while i < len(lines) and not lines[i].startswith('|||||||'):
			ours_lines.append(lines[i])
			i += 1
		# base section
		base_lines = []
		if i < len(lines) and lines[i].startswith('|||||||'):
			i += 1
			while i < len(lines) and not lines[i].startswith('======='):
				base_lines.append(lines[i])
				i += 1
		# skip =======
		if i < len(lines) and lines[i].startswith('======='):
			i += 1
		# theirs section
		theirs_lines = []
		while i < len(lines) and not lines[i].startswith('>>>>>>>'):
			theirs_lines.append(lines[i])
			i += 1
		# skip >>>>>>>
		if i < len(lines):
			i += 1
		out.append('<<<<<<< conflict base={} ours={} theirs={}\n'.format(
			base, ours, theirs,
		))
		emit_group(out, base_lines, ours_lines, theirs_lines)
		out.append('>>>>>>> conflict end\n')
	return ''.join(out)

def emit_group(out: list[str], base_lines: list[str], ours_lines: list[str], theirs_lines: list[str]) -> None:
	maxlen = max(len(base_lines), len(ours_lines), len(theirs_lines))
	for i in range(maxlen):
		b = base_lines[i] if i < len(base_lines) else None
		o = ours_lines[i] if i < len(ours_lines) else None
		t = theirs_lines[i] if i < len(theirs_lines) else None
		if b is not None: out.append('--' + b)
		if o is not None: out.append('+ ' + o)
		if t is not None: out.append(' +' + t)

if __name__ == '__main__':
	sys.exit(main(*sys.argv[1:]))
```

In `~/.config/git/config`, add
```
[merge "twocol"]
	name = two-column conflict formatter
	driver = python3 /d/dev/twocol.py %O %A %B %S %X %Y
```
In `~/.config/git/attributes`, add
```
* merge=twocol
```
and make sure git uses it:
```sh
git config --global core.attributesFile ~/.config/git/attributes
```

Now conflicts will be easier to read. Conflicted regions are shown as a [combined diff](https://git-scm.com/docs/git-diff#_combined_diff_format):
```
ok line
ok line
<<<<<<< conflict base=abc111 ours=abc222 theirs=abc333
--modified line base
+ modified line ours
 +modified line theirs
>>>>>>> conflict end
ok line
ok line
```
Each conflicted region line is prefixed by two characters, that are either space (nothing), plus (line added), or minus (line deleted).
1. The first is what `ours` did
2. The second is what `theirs` did

In the example above, both `ours` and `theirs` removed `modified line base` and replaced it with different lines.

# MSYS shell

`$DEV/msys2/*_shell.cmd` opens `$DEV/msys2/usr/bin/mintty.exe`, which has problems
with the Python installed by the official Python installers. If you prefer, you can use
`$DEV/msys2/usr/bin/bash.exe` by making a shortcut to it (on your desktop, for example).

To customize:

1. (right-click shortcut) > Properties
2. Change "Shortcut > Start in:" to be the directory you want it to open to, e.g. `%HOME%/Desktop`
3. Fiddle with settings in Options, Font, Layout, and Colors.
    - The default Windows console colours are ugly in some combinations (dark blue on black, for example). You can change the default colours easily through the [registry](#console-colours). Note that you have to change the values in the registry _before_ creating the shortcut.

## Custom shell prompt

Put this in `~/.bashrc` for a custom prompt:

```
function parse_git_branch() {
	git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}
case "$HOSTNAME" in
	host1 )
		COLOR_HOST="\033[0;32m" ;; # green
	host2 )
		COLOR_HOST="\033[1;34m" ;; # blue
	* )
		COLOR_HOST="\033[0;31m" ;; # red
esac
COLOR_PUNCT="\[\033[1;30m\]"
COLOR_RESET="\[\033[00m\]"
PROMPT_USER="\[\033[0;32m\]\u$COLOR_PUNCT@\[$COLOR_HOST\]\h$COLOR_RESET"
PROMPT_DIR="\[\033[0;33m\]\w$COLOR_RESET"
PROMPT_BRANCH="\[\033[35m\]\$(parse_git_branch)$COLOR_RESET"
export PS1="$PROMPT_USER$COLOR_PUNCT:$PROMPT_DIR$PROMPT_BRANCH"$'\n$ '
```

# Environment Variables

Environment variables in windows are under:

* (right-click start) > System > Advanced System Settings > Advanced > Environment Variables...

You can also set env vars in your `.bash_profile`/`.bashrc`.

# Python

## Dealing with PEP8-ers

Create a filter named `tabspace4`:

```
git config --global filter.tabspace4.smudge '/usr/bin/unexpand --tabs=4 --first-only'
git config --global filter.tabspace4.clean '/usr/bin/expand --tabs=4 --initial'
```

Then in the repo's `.git/info/attributes`, add:

```
*.py  filter=tabspace4
```

Then, in your (clean; if not, `stash`) repo do:

```
rm .git/index
git checkout HEAD -- "$(git rev-parse --show-toplevel)"
```

## Virtualenv

To use virtualenvs without the `activate/deactivate` nonsense, in your `.bashrc` add:

```
PYROOT="path to your python install"
VENV=.venv
case "$OSTYPE" in
	# `virtualenv` uses different directories on different OSes to keep you on your toes.
	msys | cygwin) VENV_BIN=$VENV/Scripts ;;
	*)             VENV_BIN=$VENV/bin     ;;
esac

function py {
	if [ -d "$VENV" ]; then
		local PRE=$VENV_BIN
	else
		local PRE=$PYROOT
	fi
	PYTHONPATH="." $PRE/python "$@"
}
```

and use `py` instead of `python` (and `py -m pip` instead of `pip`) from now on. To help enforce this, you should also add:

```
function pip {
	echo "Don't use \`pip\`. Use \`py -m pip\`."
}

function python {
	echo "Don't use \`python\`. Use \`py\`."
}
```

Now, when you run `py`, it first tries to use `python` inside the `.venv` of the current directory, otherwise the system-wide one.

For executables installed by python packages (e.g. `django-admin ...`), figure out the equivalent `py -m <module name> ...` for doing the same thing.

If you want to keep using the `python` executable directly, you should also add `.` to `PYTHONPATH` globally:

```
export PYTHONPATH="."
```

## Building extension modules.

Setuptools assumes you have MSVC if you use Windows. To change the compiler it uses, create `$HOME/pydistutils.cfg`:
```
[build]
compiler=mingw32
```

More details [here](/valtron/llvm-stuff/wiki/Building-Python-extension-modules-with-MinGW).


# Right-click Context Menu Entries

`git-bash` has a special `--cd` option to set the directory on startup, which regular `bash` doesn't. To get around that, create `$DEV/bash_cd.sh`:

```bash
if [ "z$1" != "z" ]; then
	cd $1
fi
bash
```

Next, create a regedit file (`*.reg`):

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Classes\Directory\Background\shell\bash]
@="Bash"
"Icon"="C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
"Position"="Bottom"

[HKEY_CURRENT_USER\SOFTWARE\Classes\Directory\Background\shell\bash\command]
@="$DEV\\msys2\\usr\\bin\\bash.exe"

[HKEY_CURRENT_USER\SOFTWARE\Classes\Directory\shell\bash]
@="Bash"
"Icon"="C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe"
"Position"="Bottom"

[HKEY_CURRENT_USER\SOFTWARE\Classes\Directory\shell\bash\command]
@="$DEV\\msys2\\usr\\bin\\bash.exe $DEV\\bash_cd.sh \"%1\""
```

Note the paths have to be Windows-style, with escaped (double) backslashes, and that the "Background" entry's command should _not_ contain `%1`. Feel free to change the "Icon" and "Position" properties. Execute the regedit file and you're done.

## Console Colours

Save and run this as a `*.reg` file if you want nicer console colours.

**Note, this doesn't affect Bash/cmd shortcuts that already exist, so you'll need to do this first.**

```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\Console]
"ColorTable00"=dword:000c0c0c
"ColorTable01"=dword:00da3700
"ColorTable02"=dword:000ea113
"ColorTable03"=dword:00dd963a
"ColorTable04"=dword:001f0fc5
"ColorTable05"=dword:00981788
"ColorTable06"=dword:00009cc1
"ColorTable07"=dword:00cccccc
"ColorTable08"=dword:00767676
"ColorTable09"=dword:00ff783b
"ColorTable10"=dword:000cc616
"ColorTable11"=dword:00d6d661
"ColorTable12"=dword:005648e7
"ColorTable13"=dword:009e00b4
"ColorTable14"=dword:00a5f1f9
"ColorTable15"=dword:00f2f2f2
```