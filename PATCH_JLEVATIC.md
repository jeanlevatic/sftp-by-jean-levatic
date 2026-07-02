# Correctif JLevatic

Cette archive contient un correctif pour l’erreur VS Code SFTP :

```txt
isDate is not a function
```

## Fichier modifié

- `src/core/remote-client/sshClient.ts`

Le correctif réintroduit une fonction `util.isDate` compatible avant le chargement de `ssh2`, car certaines anciennes versions de `ssh2` l’utilisent encore alors qu’elle a été supprimée des versions récentes de Node embarquées par VS Code.

## Version

La version du `package.json` est passée de `1.16.3` à `1.16.4` pour permettre une installation locale en mise à jour.

## Packaging

Depuis ce dossier :

```powershell
npm install
npm run package
code --install-extension .\sftp-1.16.4.vsix --force
```

Si `vsce` n’est pas installé globalement :

```powershell
npm install -g @vscode/vsce
```
