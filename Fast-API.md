Nous allons simplement ajouter une couche HTTP avec FastAPI.

**1. Architecture retenue**
<img width="883" height="265" alt="image" src="https://github.com/user-attachments/assets/38003a02-8168-4d4f-9e73-5547ce447864" />

**2. Installer FastAPI et Uvicorn**
Dans ton environnement virtuel :
`pip install fastapi "uvicorn[standard]"`


**3. Vérifie :**
`pip show fastapi`
`pip show uvicorn`

**4. Démarrer BMMAI API**
Depuis la racine du projet :
`python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload`


Tu devrais obtenir un message similaire à :
`Uvicorn running on http://127.0.0.1:8000`

**4. Tester avec Swagger**
Endpoint à tester
Ouvre dans ton navigateur :
[BMMAI API — Swagger UI](http://127.0.0.1:8000/docs?utm_source=chatgpt.com)Tu trouveras :

`POST /api/rag/ask`

Clique sur Try it out, puis utilise :
`{`
  `"question": "Explique-moi comment fonctionne Event Subscriber dans Drupal 11 selon la documentation indexée.",`
  `"top_k": 5`
`}`


Clique sur Execute.

**5. Résultat JSON attendu**
La structure devrait ressembler à ceci :
`{`
  `"question": "Explique-moi comment fonctionne Event Subscriber dans Drupal 11 selon la documentation indexée.",`
  `"answer": "Un Event Subscriber permet...",`
  `"sources": [`
    `{`
      `"document": "drupal_guide.pdf",`
      `"page": 1,`
      `"distance": 0.28,`
      `"content": "Drupal 11 permet de créer des événements personnalisés..."`
    `}`
  `]`
`}`


Les valeurs sont illustratives.

