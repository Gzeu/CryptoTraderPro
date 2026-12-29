# Note de release — Gzeu/CryptoTraderPro (schedă)

Agent local: generează notele reale din istoricul repo-ului:

```
git log --pretty=format:'%s' -30
```

Apoi grupează-le: ✨ Funcționalități noi (feat:), 🐛 Corecții (fix:), 📚 Documentație (docs:), 🔧 Altele. Sugerează bump: BREAKING→major, feat→minor, restul→patch.
Verifică ultimul tag: `git tag --sort=-v:refname | head -5`
