#include <stdio.h>
#include <stdlib.h>


typedef struct elem {
 long val; /** wartosc przechowywana w elemencie **/
 struct elem *next; /** nastepny element listy **/
} list_elem;

void add_to_list(long val, list_elem *first)
{
    while (first->next != NULL)
        first = first->next;

    list_elem *pom = malloc(sizeof(list_elem));
    pom->val = val;
    pom->next = NULL;
    first->next = pom;
}

void print_list(list_elem *first)
{
    while (first != NULL)
    {
        printf("> %ld\n", first->val);
        first = first->next;
    }
}

list_elem *get_last(list_elem *first)
{
    while (first->next != NULL)
    {
        first = first->next;
    }

    return first;
}

void remove_first(list_elem **first)
{
    list_elem *pom = *first;
    if (pom == NULL) return; // w wypadku pustej listy
    *first = (*first)->next; // to samo co *first = pom->next;
    free(pom);
}

int main()
{
    list_elem *first = malloc(sizeof(list_elem));
    first->val = 123;
    first->next = NULL;

    add_to_list(12, first);
    add_to_list(14, first);
    add_to_list(16, first);

    remove_first(&first);
    print_list(first);
    printf("last val: %ld\n", get_last(first)->val);

    return 0;
}

