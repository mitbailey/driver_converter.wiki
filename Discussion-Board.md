## Resources for research:

1. https://www.pythonguis.com/tutorials/plotting-matplotlib/
1. https://docs.python.org/3/library/configparser.html
1. https://stackoverflow.com/questions/3941917/can-the-open-file-dialog-be-used-to-select-a-folder
1. https://stackoverflow.com/questions/6227590/finding-the-users-my-documents-path
1. https://www.programiz.com/python-programming/property

## Deal with threading in class causing increase in ref count hence delete not working
```py
from sys import getrefcount
import threading
from time import sleep
import weakref

class Test:
    count = 0
    def __init__(self):
        self.done = False
        self.id = Test.count
        Test.count += 1
        self.thread = threading.Thread(target = Test.fcn, 
                                         args = [weakref.proxy(self)]) # NOTE: pass this object
                                                                       # without increasing refcount

        print('Created:', self.id)

    def start(self):
        self.thread.start()

    def __del__(self):
        # print('++++++++++++++++++')
        # print('Deleting %d'%(self.id))
        self.done = True
        self.thread.join()
        # print('Deleted %d'%(self.id))
        # print('------------------')

    @staticmethod
    def fcn(arg):
        print('Thread starting: %d'%(arg.id))
        while not arg.done:
            # print('Sleeping for 1 second...')
            sleep(1)
        print('Thread exiting: %d'%(arg.id))

    

objs = [Test() for _ in range(10)]
for obj in objs:
    obj.start()
del obj # NOTE: VERY important. Without this, there is an extra reference 
        # for the last element of the list.

# NOTE: Use index to iterate over list of objects!

n = 10
clr = 0
for i in range(n):
    print(' '*clr, end = '\r')
    msg = 'Remaining: %d s'%(n - i)
    clr = len(msg)
    print(msg, end = '\r')
    sleep(1)
print()
del objs # NOTE: works only where all other references created by iterating over 
         # the list are deleted
```