## Resources for research:

1. https://www.pythonguis.com/tutorials/plotting-matplotlib/
1. https://docs.python.org/3/library/configparser.html
1. https://stackoverflow.com/questions/3941917/can-the-open-file-dialog-be-used-to-select-a-folder
1. https://stackoverflow.com/questions/6227590/finding-the-users-my-documents-path

## Deal with threading in class causing increase in ref count hence delete not working
```py
import threading
from time import sleep
import weakref

class Test:
    def __init__(self):
        self.done = False
        self.thread = threading.Thread(target = Test.fcn, args = [weakref.proxy(self)])
        print(self)

    def start(self):
        self.thread.start()

    def __del__(self):
        print('Deleting')
        self.done = True
        self.thread.join()
        print('Deleted')

    @staticmethod
    def fcn(arg):
        print('Thread starting:', end='')
        print(arg)
        while not arg.done:
            # print('Sleeping for 1 second...')
            sleep(1)
        print('Thread exiting:', end='')
        print(arg)
    

a = Test()
b = Test()
a.start()
b.start()
n = 4
for i in range(n):
    print('Remaining: %d s'%(n - i), end = '\r')
    sleep(1)
print()
del a, b
```