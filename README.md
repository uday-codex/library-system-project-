# library-system-project-
first repo
library = {

       'AI and ML related books': 'shelf no. 2',
       'engineering mathematics': 'shelf no. 4',
       'engineering physics': 'shelf no. 6',
       'C/C++ books': 'shelf no. 1',
       'engineering chemistry':'shelf no. 5',
       'python books': 'shelf no. 3',
       'HTML/CSS books': 'shelf no. 10',
       'javascript books': 'shelf no. 7',
       'java books': 'shelf no. 13',
       'SQL books': 'shelf no. 11',
       'data science books': 'shelf no. 9',
       'magazines': 'shelf no. 20',
       'newspapers': 'shelf no. 19',
       'novels': 'shelf no. 12',
       'civil engineering related books': 'shelf no. 15',
       'mechanical engineering related books': 'shelf no. 17',
       'electronic and electrical engineering related books': 'shelf no. 16',
       'aerospace engineering related books': 'shelf no. 18',
       'CSE fundamental books': 'shelf no. 14',
}
book_name = input("Enter book name: ")
shelf = library.get(book_name,"book not found in the library.")
print(shelf)
