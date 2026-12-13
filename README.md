# APC Cas Kaggle 
# Cost de les assegurances mèdiques

1751094 - Alexis Derek Acosta Ledezma

1749104 - Ivan Mariscal Benajas

## Pregunta

Podem predir quant li costa a l'assegurança mèdica una persona en un any a partir de la seva edat,sexe,bmi,fills,si fuma i la regió on viu?

## Dades

Medical Cost Personal Datasets de Kaggle
https://www.kaggle.com/datasets/mirichoi0218/insurance

Son 1338 persones dels Estats Units i 7 columnes. L'atribut a predir és charges, en dolars. És un problema de regressió.

## Estructura

- data/insurance.csv, les dades
- notebooks/01_exploracio.ipynb, anàlisi dels atributs i correlacions
- notebooks/02_models.ipynb, baseline, comparació de models, cerca d'hiperparàmetres i resultats al test
- requirements.txt, llibreries necessàries

## Resultats

Hem provat Ridge, Ridge polinòmic, KNN i un arbre de decisió, i els hem comparat amb validació creuada i GridSearchCV mirant sobretot el MAE.

El model final és un arbre de decisió amb profunditat màxima 6 i un mínim de 20 persones per fulla. A la validació creuada té un MAE de 2720 dolars, i al test, que només hem fet servir un cop, un MAE de 2605 dolars i un R² de 0.868. La baseline, que sempre prediu la mitjana, té un MAE de 9593 dolars al test.

El que més determina el cost és si la persona fuma, seguit de l'edat. Els errors més grans són persones que no fumen però paguen molt, segurament per malalties que no surten a les dades.

## Com executar-ho

Obrir cada notebook a Google Colab i fer Executar tot. Les dades es llegeixen directament del repositori. La llavor està fixada a 42, així que els resultats surten sempre iguals.

En local, instal·lar les llibreries amb pip install -r requirements.txt i obrir els notebooks amb Jupyter.

## Ús d'IA

Hem fet servir Claude i ChatGPT per organitzar la feina, resoldre dubtes de teoria, revisar el codi i ajudar-nos a redactar alguns textos. Tot el que hi ha l'hem executat i revisat nosaltres, i les decisions sobre les dades, la mètrica i el model final les hem pres nosaltres.