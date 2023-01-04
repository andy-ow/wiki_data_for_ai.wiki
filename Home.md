About
Get pages from wikipedia. Start from a given page, and follow links which meet some criteria. Create a list of context/questions/answers. These can be then feed to an openai model for training.

Based on [openai-cookbook example](https://github.com/openai/openai-cookbook/blob/main/examples/fine-tuned_qa/olympics-1-collect-data.ipynb)

Installation:

    pip install wiki_data_for_ai

Example usage:


    from wiki_data_for_ai import get_wiki
    df = get_wiki('2020 Summer Olympics',
                  title_filter=lambda title: '2020' in title and 'olympi' in title.lower(),
                  verbose=True)
    df.to_csv('podatki.csv')

