# General

## Do I Need to Modify the PATH Variable for This Bundle?

No. All bundle commands should also work if `PATH` does not contain the location of the TeX commands.

# Troubleshooting

## Something Does Not Work as Expected. What can I Do?

If you have trouble with the LaTeX  bundle, then please try the following steps.

### <a name="bundle"></a> Remove Bundle Modifications

Make sure that you only have a single version of the LaTeX bundle. For that purpose, please open Terminal (located in `/Applications/Utilities`) and enter the following command:

```sh
mdfind -name '"latex.tmbundle"c' | grep -iE '\.tmbundle$'
```

The command above should only output the following bundle directory:

```sh
$HOME/Library/Application Support/TextMate/Managed/Bundles/LaTeX.tmbundle
```

. The variable `$HOME` above is the location of your home directory. For example, for the user `rene` the output of the command should be

```
/Users/rene/Library/Application Support/TextMate/Managed/Bundles/LaTeX.tmbundle
```

. If the command prints other directories, then please remove them. After that restart TextMate (<kbd>^</kbd> + <kbd>⌘</kbd>  + <kbd>Q</kbd>) and check if your problem persists.

### <a name="defaults"></a> Revert to Defaults

If removing bundle modifications did not fix your problem, then you can also try to reset TextMate to its initial state. For that please follow the steps given [here](https://github.com/textmate/textmate/wiki/Reverting-To-Defaults).

Since removing all your modifications to TextMate is a rather drastic step, that might not even fix your problem, you can also try a clean installation first. One easy way to do this is to enable the **guest user**.  For that purpose open `System Preferences`, go to `User & Groups` → `Guest User` and check the box `Allow guests to log in to this computer`. After you did that, log in to the guest user account and check if your issue is still persists. If it does, then please [create a new issue](https://github.com/textmate/latex.tmbundle/issues/new).

### Create an Issue Describing Your Problem

Before you create a new issue that describes a bug in TextMate’s LaTeX bundle please try the steps described in [“Remove Bundle Modifications”](#bundle) and [“Revert to Defaults”](#defaults). If you already did that, then please read about [how to write  good bug reports](https://github.com/textmate/textmate/wiki/Writing-Bug-Reports). After that check if there is already an issue that describes the same problem [here](https://github.com/textmate/latex.tmbundle/issues). If not, then please [create a new issue](https://github.com/textmate/latex.tmbundle/issues/new) and provide steps to reproduce the problem.
