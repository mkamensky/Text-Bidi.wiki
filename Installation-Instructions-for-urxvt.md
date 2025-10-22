To add bidi support to URxvt:

0. On a Debian derivative, such as Ubuntu, install `libtext-bidi-perl` and skip towards 4. Otherwise:

1. Install a minimal CPAN package manager such as cpanminus, "a script to get, unpack, build and install modules from CPAN and does nothing else", as [follows](https://stackoverflow.com/a/2980715)

```sh
wget -O- http://cpanmin.us | perl - -l ~/perl5 App::cpanminus local::lib
eval `perl -I ~/perl5/lib/perl5 -Mlocal::lib`
echo 'eval `perl -I ~/perl5/lib/perl5 -Mlocal::lib`' >> ~/.profile
echo 'export MANPATH=$HOME/perl5/man:$MANPATH' >> ~/.profile
```

2. Install the fribidi library together with its headers through your distributions package manager.
    For example in Opensuse `fribidi` and `fribidi-devel`. 
    In Debian derivates such as Ubuntu or Linux Mint, `libfribi-bin` and `libfribidi-dev`. 

3. Install the `Text::Bidi` CPAN package by `cpanm Text::Bidi`.

4. Add the `URxvt` extension `bidi` by 

```sh
mkdir -p ~/.urxvt/ext
wget -O ~/.urxvt/ext/bidi https://metacpan.org/release/Text-Bidi/source/misc/bidi?raw=1 
```

and appending `bidi` to the list right to the `Urxvt.perl-ext` entry in `~/.Xresources`. Additional resources are documented in the plugin file.

5. Either log out and log in again, or reload `.Xresources` by `xrdb merge ~/.Xresources` and killing and restarting all `urxvtd`, `urxvtc` and `urxvt` processes.

6. To (optionally) inform the text editor Vim of the newly won bidi capabilities of URxvt, add the following lines to `~/.vimrc`:

```vim
" URxvt supports bidi by bidi extension
if &term =~ '^rxvt-unicode'
  set termbidi
endif
```