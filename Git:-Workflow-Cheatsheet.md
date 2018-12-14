# Table of Contents
* [Branch conventions](#branch-conventions)
***

## Branch conventions

<table>
    <thead>
        <tr>
            <th></th>
            <th colspan=4 align="center">Branches</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Conventions</b></td>
            <td align="center"><i>Feature/</i></td>
            <td align="center"><i>Bugfix/</i></td>
            <td align="center"><i>Release/</i></td>
            <td align="center"><i>Hotfix/</i></td>
        </tr>
        <tr>
            <td align="right">Branch off</td>
            <td align="center" colspan=2><kbd>develop</kbd></td>
            <td align="center"><kbd>develop</kbd></td>
            <td align="center"><kbd>master</kbd></td>
        </tr>
        <tr>
            <td align="right">Merge into</td>
            <td align="center" colspan=2><kbd>develop</kbd></td>
            <td align="center" colspan=2><kbd>develop</kbd> + <kbd>master</kbd></td>
        </tr>
        <tr>
            <td align="right">Naming</td>
            <td align="center"><b>feature/xxx-#</b></td>
            <td align="center"><b>bugfix/xxx-#</b></td>
            <td align="center"><b>release/#</b></td>
            <td align="center"><b>hotfix/#</b></td>
        </tr>
        <tr>
            <td align="right">xxx-</td>
            <td align="center" colspan=2><kbd>app-</kbd><br><kbd>frontend-</kbd><br><kbd>backend-</kbd></td>
            <td align="center" colspan=2>-</td>
        </tr>
        <tr>
            <td align="right">#</td>
            <td align="center" colspan=4># in the <a href="https://github.com/chalmersteknologkonsulter/MIS/issues">tracker</a></td>
        </tr>
        <tr>
            <td align="right">Examples</td>
            <td align="center"><kbd>feature/app-0</kbd><br><kbd>feature/frontend-0</kbd><br><kbd>feature/backend-0</kbd></td>
            <td align="center"><kbd>bugfix/app-0</kbd><br><kbd>feature/bugfix-0</kbd><br><kbd>bugfix/backend-0</kbd></td>
            <td align="center"><kbd>release/0</kbd></td>
            <td align="center"><kbd>hotfix/0</kbd></td>
        </tr>
    </tbody>
</table>

***  

## Common operations

<table>
    <thead>
        <tr>
            <th></th>
            <th colspan=4 align="center">Branches</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>Conventions</b></td>
            <td align="center"><i>Feature/</i></td>
            <td align="center"><i>Bugfix/</i></td>
            <td align="center"><i>Release/</i></td>
            <td align="center"><i>Hotfix/</i></td>
        </tr>
        <tr>
            <td align="right">Create</td>
            <td align="center"><kbd>git checkout develop</kbd><br><kbd>git pull</kbd><br><kbd>git checkout -b feature/xxx-#</kbd></td>
            <td align="center"><kbd>git checkout develop</kbd><br><kbd>git pull</kbd><br><kbd>git checkout -b bugfix/xxx-#</kbd></td>
            <td align="center"><kbd>git checkout develop</kbd><br><kbd>git pull</kbd><br><kbd>git checkout -b release/#</kbd></td>
            <td align="center"><kbd>git checkout master</kbd><br><kbd>git pull</kbd><br><kbd>git checkout -b hotfix/#</kbd></td>
    </tbody>
</table>