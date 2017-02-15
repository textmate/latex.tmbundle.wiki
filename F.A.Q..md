# F.A.Q.

## Troubleshooting

### Something Does Not Work as Expected. What can I Do?

If you have trouble with the LaTeX  bundle, then please try the following steps.

#### Remove Bundle Modifications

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

. If the command prints other directories, then please remove them. After that restart TextMate and check if your problem persists.