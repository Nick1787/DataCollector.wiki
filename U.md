DataCollector is a python class which makes it easy to collect and process data without spending the time creating data structures to store the data.  This is ideal for simulations as the the class is flexible to handle any number of data points without having to alter the main code structure.

# How To Use
     #import and instantiate a new data collector
     import DataCollector
     DC = DataCollector.DataCollector()
     
     #add parameters you want to record
     DC.addParams(['i','p']);

     #run simulation
     for i in range(0, 10):
         p = 2*i
         DC.slurp()

     #print results
     DC.get('i')        
     DC.get('p')

Out[1]: array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
Out[2]: array([0, 2, 4, 6, 8, 10, 12, 14, 16, 18])


