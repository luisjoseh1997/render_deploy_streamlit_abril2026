markdown
# Iris Streamlit Render

## Estructura

```bash
render_deploy_streamlit_abril2026/
├── app.py
├── requirements.txt
└── models/
    └── decision_tree_classifier_default_42.sav
```

## Ejecutar en local

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Importante

Coloca tu modelo entrenado en:

```bash
models/decision_tree_classifier_default_42.sav
```

## Deploy en Render

- Build Command: pip install -r requirements.txt
- Start Command: streamlit run app.py --server.port $PORT --server.address 0.0.0.0

## URL de la aplicacion en Render

https://render-deploy-streamlit-abril2026-fftw.onrender.com
