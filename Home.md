#!/use/bin/python

import os,time,sys

file = str(raw_input("[*]please enter a file path : "))

file_size = os.path.getsize(file)

while file_size == 10:
	print "file is ok in " + time_ctime()
	time.stime(2)
	file_size = os.path.getsize(file)
else:
	print "File has been edited in " + time.ctime()




