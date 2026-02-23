# Implémentation demandée : bouton "Ajouter recette" dans la modale

Le dépôt actuel ne contient pas de code applicatif (uniquement `.gitkeep`).

Pour implémenter votre demande (*récupérer automatiquement le DIW sélectionné dans la modale*), voici la logique à appliquer dans le composant de la modale :

1. Stocker le DIW sélectionné au niveau parent (`selectedDiw`).
2. Ouvrir la modale en lui passant `selectedDiw` en prop (ou via store global).
3. Pré-remplir le champ DIW du formulaire avec `selectedDiw` à l'ouverture.
4. Désactiver le champ si vous voulez empêcher les changements manuels.
5. Envoyer `selectedDiw` dans le payload au clic sur "Ajouter recette".

Exemple (pseudo-code) :

```ts
const [selectedDiw, setSelectedDiw] = useState<Diw | null>(null);
const [isModalOpen, setModalOpen] = useState(false);

function onOpenAddRecetteModal() {
  if (!selectedDiw) return;
  setModalOpen(true);
}

// Dans la modale
useEffect(() => {
  if (isOpen && selectedDiw) {
    form.setValue('diwId', selectedDiw.id);
  }
}, [isOpen, selectedDiw]);

async function onSubmit(values) {
  await api.createRecette({
    ...values,
    diwId: selectedDiw?.id ?? values.diwId,
  });
}
```
