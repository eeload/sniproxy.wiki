Idea for faster table lookups.

Requirements, support leading wildcards e.g. *.edu

Convert hostname into list of labels:

    www.example.com -> {"com", "example", "www"}


Chained tables, search TLD first, then down domain hierarchy like DNS. At each
step check for both wildcard entry and exact match


Tables will look something like this (Perl hash notation):

    {
        'com' => {
            'example' => {
                'www' => BACKEND
            }
        }
        'edu' => {
            '*' => BACKEND
        }
    }



    struct Node {
        Node *children;
        Backend backend;
    }
