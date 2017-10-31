##
### Installation from GNOME Extensions

The easiest way to install Dash-to-Panel is from [GNOME Extensions](https://extensions.gnome.org/extension/1160/dash-to-panel/).

## 
### Installation from Github

The extension can be installed directly from source, either for the convenience of using git or to test the latest development version. Please be aware that if you install the extension from git, Gnome will no longer notify you of future updates available from extensions.gnome.org.

Clone the desired branch with git
<pre>git clone https://github.com/jderose9/dash-to-panel</pre>
or download the branch from github. A simple Makefile is included. Then run
<pre>
make install
</pre>
to install the extension in your home directory. A Shell reload is required <code>Alt+F2 r Enter</code> and the extension has to be enabled  with *gnome-tweak-tool* or with *dconf*.