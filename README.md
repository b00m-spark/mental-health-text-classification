This project explores **mental health text classification** using transformer-based NLP models.  
Given a text statement (e.g. *"I feel hopeless and want to give up"*), the model predicts its degree of depression.

- Loads a Kaggle dataset on mental health statements.
- Samples a smaller subset and runs a Hugging Face transformer model to classify the texts
- Compares predictions with original data labels
- Reflect on the project's limitation and the way forward

## Model Citation
@inproceedings{poswiata-perelkiewicz-2022-opi,
    title = "{OPI}@{LT}-{EDI}-{ACL}2022: Detecting Signs of Depression from Social Media Text using {R}o{BERT}a Pre-trained Language Models",
    author = "Po{\'s}wiata, Rafa{\l} and Pere{\l}kiewicz, Micha{\l}",
    booktitle = "Proceedings of the Second Workshop on Language Technology for Equality, Diversity and Inclusion",
    month = may,
    year = "2022",
    address = "Dublin, Ireland",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2022.ltedi-1.40",
    doi = "10.18653/v1/2022.ltedi-1.40",
    pages = "276--282",
}