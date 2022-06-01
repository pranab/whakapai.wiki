# API Documentation for matumizi package

Contains API documentation for the following 5 modules
* util : generic utility function
* multi : machine learning related utility functions
* sampler : sampling from various parametric and non parametric statistical distribution
* stats : statistics related utility functions
* daexp : various kinds of data exploration
* mcsim : monte carlo simulation


## Documentation for util module


NAME
    matumizi.util

CLASSES
    builtins.object
        DummyVarGenerator
        StepFunction
    
    class DummyVarGenerator(builtins.object)
     |  DummyVarGenerator(rowSize, catValues, trueVal, falseVal, delim=None)
     |  
     |  dummy variable generator for categorical variable
     |  
     |  Methods defined here:
     |  
     |  __init__(self, rowSize, catValues, trueVal, falseVal, delim=None)
     |      initilizer
     |      
     |      Parameters
     |              rowSize : row size
     |              catValues : dictionary with field index as key and list of categorical values as value
     |              trueVal : true value, typically "1"
     |              falseval : false value , typically "0"
     |              delim : field delemeter
     |  
     |  processRow(self, row)
     |      encodes categorical variables, returning as delemeter separate dstring or list
     |      
     |      Parameters
     |              row : row either delemeter separated string or list
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class StepFunction(builtins.object)
     |  StepFunction(*values)
     |  
     |  step function
     |  
     |  Parameters
     |  
     |  Methods defined here:
     |  
     |  __init__(self, *values)
     |      initilizer
     |      
     |      Parameters
     |              values : list of tuples, wich each tuple containing 2 x values and corresponding y value
     |  
     |  find(self, x)
     |      finds step function value
     |      
     |      Parameters
     |              x : x value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS

    addToKeyedCounter(dCounter, key, count=1)
        add to to keyed counter
        
        Parameters
                dCounter : dictionary of counters
                key : dictionary key
                count : count to add
    
    appendKeyedList(dList, key, elem)
        keyed list
        
        Parameters
                dList : dictionary of lists
                key : dictionary key
                elem : value to append
    
    areAllFieldsIncluded(ldata, columns)
        return True id all indexes are in the columns
        
        Parameters
                ldata : list data
                columns : column indexes
    
    arrayContains(arr, item)
        checks if array contains an item 
        
        Parameters
                arr : list data
                item : item to search
    
    asFloatList(items)
        returns float list
        
        Parameters
                items : list data
    
    asIntList(items)
        returns int list
        
        Parameters
                items : list data
    
    assertEqual(value, veq, msg)
        assert equal to
        
        Parameters
                value : value
                veq : value to be equated with
                msg : error msg
    
    assertGreater(value, vmin, msg)
        assert greater than 
        
        Parameters
                value : value
                vmin : minimum value
                msg : error msg
    
    assertGreaterEqual(value, vmin, msg)
        assert greater than 
        
        Parameters
                value : value
                vmin : minimum value
                msg : error msg
    
    assertInList(value, values, msg)
        assert contains in a list
        
        Parameters
                value ; balue to check for inclusion
                values : list data
                msg : error msg
    
    assertLesser(value, vmax, msg)
        assert less than
        
        Parameters
                value : value
                vmax : maximum value
                msg : error msg
    
    assertLesserEqual(value, vmax, msg)
        assert less than
        
        Parameters
                value : value
                vmax : maximum value
                msg : error msg
    
    assertWithinRange(value, vmin, vmax, msg)
        assert within range
        
        Parameters
                value : value
                vmin : minimum value
                vmax : maximum value
                msg : error msg
    
    createLogger(name, logFilePath, logLevName)
        creates logger
        
        Parameters
                name : logger name
                logFilePath : log file path
                logLevName : log level
    
    createMap(*values)
        create disctionary with results
        
        Parameters
                values : sequence of key value pairs
    
    curTimeMs()
        current time in ms
    
    dayAlign(ts)
        day aligned time        
        
        Parameters
                ts : time stamp in sec
    
    dayOfWeek(ts)
        day of week
        
        Parameters
                ts : time stamp in sec
    
    drawHist(ldata, myTitle, myXlabel, myYlabel, nbins=10)
        draw histogram
        
        Parameters
                ldata : list data
                myTitle : title
                myXlabel : x label
                myYlabel : y label 
                nbins : num of bins
    
    drawLine(data, yscale=None)
        line plot
        
        Parameters
                data : list data
                yscale : y axis scale
    
    drawPairPlot(x, y1, y2, xlabel, ylabel, y1label, y2label)
        line plot of 2 lines
        
        Parameters
                x : x values
                y1 : first y values
                y2 : second y values
                xlabel : x labbel
                ylabel : y label
                y1label : first plot label
                y2label : second plot label
    
    drawPlot(x, y, xlabel, ylabel)
        line plot
        
        Parameters
                x : x values
                y : y values
                xlabel : x axis label
                ylabel : y axis label
    
    exitWithMsg(msg)
        print message and exit
        
        Parameters
                msg : message
    
    extractFields(line, delim, keepIndices)
        breaks a line into fields and keeps only specified fileds and returns new line
        
        Parameters
                line ; deli separated string
                delim : delemeter
                keepIndices : list of indexes to fields to be retained
    
    extractList(data, indices)
        extracts list from another list, given indices
        
        Parameters
                remIndices : list data
                indices : list of indexes to fields to be retained
    
    extractTypesFromString(types)
        extracts column data types and set values for categorical variables 
        
        Parameters
                types : encoded type information
    
    fileFiltRecGen(filePath, filt, delim=',')
        file record generator with  row filter applied
        
        Parameters
                filePath ; file path
                filt : row filter
                delim : delemeter
    
    fileFiltSelFieldsRecGen(filePath, filt, columns, delim=',')
        file record generator with  row and column filter applied
        
        Parameters
                filePath ; file path
                filt : row filter
                columns : column indexes as int array or coma separated string
                delim : delemeter
    
    fileLineCount(fPath)
        number of lines ina file 
        
        Parameters
                fPath : file path
    
    fileMutatedFieldsRecGen(dirPath, mutator, delim=',')
        file record generator with some columns mutated 
        
        Parameters
                dirPath ; file path
                mutator : row field mutator
                delim : delemeter
    
    fileRecGen(filePath, delim=',')
        file record generator
        
        Parameters
                filePath ; file path
                delim : delemeter
    
    fileSelFieldsRecGen(dirPath, columns, delim=',')
        file record generator given column indices 
        
        Parameters
                filePath ; file path
                columns : column indexes as int array or coma separated string
                delim : delemeter
    
    fileTypedRecGen(filePath, ftypes, delim=',')
        file typed record generator
        
        Parameters
                filePath ; file path
                ftypes : list of field types
                delim : delemeter
    
    findIntersection(lOne, lTwo)
        find intersection elements between 2 lists
        
        Parameters
                lOne : first list of data
                lTwo : second list of data
    
    findRank(e, values)
        find rank of value in a list
        
        Parameters
                e : value to compare with
                values : list data
    
    findRanks(toBeRanked, values)
        find ranks of values in one list in another list
        
        Parameters
                toBeRanked : list of values for which ranks are found
                values : list in which rank is found :
    
    floatRange(beg, end, incr)
        generates float range
        
        Parameters
                beg :range begin
                end: range end
                incr : range increment
    
    formatAny(value, label=None)
        formats any obkect with optional label
        
        Parameters
                value : data value
                label : label for data
    
    formatFloat(prec, value, label=None)
        formats a float with optional label
        
        Parameters
                prec : precision
                value : data value
                label : label for data
    
    genID(size)
        generates ID
        
        Parameters
                size : size of ID
    
    genIdList(numId, idSize)
        generate list of IDs
        
        Parameters:
                numId: number of Ids
                idSize: ID size
    
    genIpAddress()
        generates IP address
    
    genLatLong(lat1, long1, lat2, long2)
        generate lat log within limits
        
        Parameters
                lat1 : lat of 1st point
                long1 : long of 1st point
                lat2 : lat of 2nd point
                long2 : long of 2nd point
    
    genLowCaseID(size)
        generates ID consisting of lower case chars
        
        Parameters
                size : size of ID
    
    genNameInitial()
        generate name initial
    
    genNumID(size)
        generates ID consisting of digits onl
        
        Parameters
                size : size of ID
    
    genNumIdList(numId, idSize)
        generate list of numeric IDs
        
        Parameters:
                numId: number of Ids
                idSize: ID size
    
    genPhoneNum(arCode)
        generates phone number
        
        Parameters
                arCode: area code
    
    genRandomIntListWithinRange(size, minLim, maxLim)
        random unique list of integers within range
        
        Parameters
                size : size of returned list
                minLim : minimum
                maxLim : maximum
    
    geoDistance(lat1, long1, lat2, long2)
        find geo distance in ft
        
        Parameters
                lat1 : lat of 1st point
                long1 : long of 1st point
                lat2 : lat of 2nd point
                long2 : long of 2nd point
    
    getAllFiles(dirPath)
        get all files recursively
        
        Parameters
                dirPath : directory path
    
    getAllIndex(ldata, fldata)
        get ALL indexes of list elements
        
        Parameters
                ldata : list data to find index in
                fldata : list data for values for index look up
    
    getAlphaNumCharCount(sdata)
        number of alphabetic and numeric charcters in a string 
        
        Parameters
                sdata : string data
    
    getColMinMax(table, col)
        return min, max values of a column
        
        Parameters
                table : tabular data
                col : column index
    
    getFileAsFiltFloatMatrix(dirPath, filt, columns, delim=',')
        extracts float matrix from csv file given row filter and column indices with each row being 
        concatenation of  extracted column values row size = num of columns
        
        Parameters
                dirPath : file path
                columns : indexes of columns
                filt : row filter lambda
                delim : delemeter
    
    getFileAsFloatColumn(dirPath)
        grt float list from a file with one float per row
        
        Parameters
                dirPath : file path
    
    getFileAsFloatMatrix(dirPath, columns, delim=',')
        extracts float matrix from csv file given column indices with each row being concatenation of  
        extracted column values row size = num of columns
        
        Parameters
                dirPath : file path
                columns : indexes of columns
                delim : delemeter
    
    getFileAsIntMatrix(dirPath, columns, delim=',')
        extracts int matrix from csv file given column indices with each row being  concatenation of 
        extracted column values row size = num of columns
        
        Parameters
                dirPath : file path
                columns : indexes of columns
                delim : delemeter
    
    getFileAsTypedRecords(dirPath, types, delim=',')
        extracts typed records from csv file with each row being concatenation of  
        extracted column values 
        
        Parameters
                dirPath : file path
                types : data types
                delim : delemeter
    
    getFileColsAsTypedRecords(dirPath, columns, types, delim=',')
        extracts typed records from csv file given column indices with each row being concatenation of  
        extracted column values 
        
        Parameters
        Parameters
                dirPath : file path
                columns : column indexes
                types : data types
                delim : delemeter
    
    getFileColumnAsFloat(dirPath, index, delim=',')
        get float fileds from a file
        
        Parameters
                dirPath : file path
                index : index
                delim : delemeter
    
    getFileColumnAsInt(dirPath, index, delim=',')
        get float fileds from a file
        
        Parameters
                dirPath : file path
                index : index
                delim : delemeter
    
    getFileColumnAsString(dirPath, index, delim=',')
        get string column from a file
        
        Parameters
                dirPath : file path
                index : index
                delim : delemeter
    
    getFileColumnsAsString(dirPath, indexes, delim=',')
        get multiple string columns from a file
        
        Parameters
                dirPath : file path
                indexes : indexes of columns
                delim : delemeter
    
    getFileColumnsMinMax(dirPath, columns, dtype, delim=',')
        extracts numeric matrix from csv file given column indices. For each column return min and max
        
        Parameters
                dirPath : file path
                columns : column indexes
                dtype : data type
                delim : delemeter
    
    getFileContent(fpath, verbose=False)
        get file contents in directory
        
        Parameters
                fpath ; directory path
                verbose : verbosity flag
    
    getFileLines(dirPath, delim=',')
        get lines from a file
        
        Parameters
                dirPath : file path
                delim : delemeter
    
    getFileSampleLines(dirPath, percen, delim=',')
        get sampled lines from a file
        
        Parameters
                dirPath : file path
                percen : sampling percentage
                delim : delemeter
    
    getMultipleFileAsFloatMatrix(dirPathWithCol, delim=',')
        extracts float matrix from from csv files given column index for each file. 
        num of columns  = number of rows in each file and num of rows = number of files
        
        Parameters
                dirPathWithCol: list of file path and collumn index pair
                delim : delemeter
    
    getMultipleFileAsInttMatrix(dirPathWithCol, delim=',')
        extracts int matrix from from csv files given column index for each file. 
        num of columns  = number of rows in each file and num of rows = number of files
        
        Parameters
                dirPathWithCol: list of file path and collumn index pair
                delim : delemeter
    
    getOneFileContent(fpath)
        get one file contents
        
        Parameters
                fpath : file path
    
    getRecAsTypedRecord(rec, types, delim=None)
        converts record to  typed records 
        
        Parameters
                rec : delemeter separate string or list of string
                types : field  data types
                delim : delemeter
    
    hourAlign(ts)
        hour aligned time       
        
        Parameters
                ts : time stamp in sec
    
    hourOfDay(ts)
        hour of day
        
        Parameters
                ts : time stamp in sec
    
    hourOfDayAlign(ts, hour)
        hour of day aligned time        
        
        Parameters
                ts : time stamp in sec
                hour : hour of day
    
    incrKeyedCounter(dCounter, key)
        increment keyed counter
        
        Parameters
                dCounter : dictionary of counters
                key : dictionary key
    
    isBinary(data)
        true if all elements either 0 or 1
        
        Parameters
                data : binary data
    
    isCategorical(data)
        true if all elements int or string
        
        Parameters
                data : data value
    
    isFloat(data)
        true if all elements  float
        
        Parameters
                data : numeric data list
    
    isInRange(val, minv, maxv)
        checks if within range
        
        Parameters
                val : data value
                minv : minimum
                maxv : maximum
    
    isInteger(data)
        true if all elements int 
        
        Parameters
                data : numeric data list
    
    isIntvLess(rOne, rTwo)
        checks if first iterval is less than second
        
        Parameters
                rOne : first interval boundaries
                rTwo : second interval boundaries
    
    isIntvOverlapped(rOne, rTwo)
        checks overlap between 2 intervals
        
        Parameters
                rOne : first interval boundaries
                rTwo : second interval boundaries
    
    isNumber(st)
        Returns True is string is a number
        
        Parameters
                st : string value
    
    isNumeric(data)
        true if all elements int or float
        
        Parameters
                data : numeric data list
    
    maxLimit(val, limit)
        max limit
        Parameters
    
    maxListDist(l1, l2)
        maximum list element difference between 2 lists
        
        Parameters
                l1 : first list data
                l2 : second list data
    
    minLimit(val, limit)
        min limit
        Parameters
    
    minuteAlign(ts)
        minute aligned time     
        
        Parameters
                ts : time stamp in sec
    
    monthOfYear(ts)
        month of year
        
        Parameters
                ts : time stamp in sec
    
    multMinuteAlign(ts, min)
        multi minute aligned time       
        
        Parameters
                ts : time stamp in sec
                min : minute value
    
    multVector(values, vrange)
        multiplies a list within value  range
        
        Parameters
                values : list of values
                vrange : fraction of vaue to be used to update
    
    mutateList(values, numMutate, vmin, vmax)
        mutate list multiple times
        
        Parameters
                values : list value
                numMutate : num of mutations
                vmin : minimum of value range
                vmax : maximum of value range
    
    mutateString(val, numMutate, ctype)
        mutate string multiple times
        
        Parameters
                val : string value
                numMutate : num of mutations
                ctype : type of character to mutate with
    
    pastTime(interval, unit)
        current and past time
        
        Parameters
                interval : time interval
                unit: time unit
    
    preturbScalar(value, vrange)
        preturbs a mutiplicative value within range
        
        Parameters
                value : data value
                vrange : value delta  fraction
    
    preturbScalarAbs(value, vrange)
        preturbs an absolute value within range
        
        Parameters
                value : data value
                vrange : value delta  absolute
    
    preturbVector(values, vrange)
        preturbs a list within range
        
        Parameters
                values : list data
                vrange : value delta  fraction
    
    printList(values)
        pretty print list
        
        Parameters
                values : list of values
    
    printMap(values, klab, vlab, precision, offset=16)
        pretty print hash map
        
        Parameters
                values : dictionary of values
                klab : label for key
                vlab : label for value
                precision : precision
                offset : left justify offset
    
    printPairList(values, lab1, lab2, precision, offset=16)
        pretty print list of pairs
        
        Parameters
                values : dictionary of values
                lab1 : first label
                lab2 : second label
                precision : precision
                offset : left justify offset
    
    processCmdLineArgs(expectedTypes, usage)
        process command line args and returns args as typed values
        
        Parameters
                expectedTypes : expected data types of arguments
                usage : usage message string
    
    randomShiftVector(values, smin, smax)
        shifts  a list by a random quanity with a range
        
        Parameters
                values : list data
                smin : samplinf minimum
                smax : sampling maximum
    
    rangeSample(val, minLim, maxLim)
        if out side range sample within range
        
        Parameters
                val : value
                minLim : minimum
                maxLim : maximum
    
    range_limit(val, minv, maxv)
        range limit a value
        
        Parameters
                val : data value
                minv : minimum
                maxv : maximum
    
    remFields(line, delim, remIndices)
        removes fields from delim separated string
        
        Parameters
                line ; delemeter separated string
                delim : delemeter
                remIndices : list of indexes to fields to be removed
    
    removeNan(values)
        removes nan from list
        
        Parameters
                values : list data
    
    restoreObject(filePath)
        restores an object
        
        Parameters
                filePath : file path to restore object from
    
    safeAppend(values, value)
        append only if not None
        
        Parameters
                values : list value
                value : value to append
    
    saveObject(obj, filePath)
        saves an object
        
        Parameters
                obj : object
                filePath : file path for saved object
    
    secDegPolyFit(x1, y1, x2, y2, x3, y3)
        second deg polynomial   
        
        Parameters
                x1 : 1st point x
                y1 : 1st point y
                x2 : 2nd point x
                y2 : 2nd point y
                x3 : 3rd point x
                y3 : 3rd point y
    
    selectOtherRandomFromList(ldata, cval)
        select an element randomly from a list excluding the given one
        
        Parameters
                ldata : list data
                cval : value to be excluded
    
    selectRandomFromDict(ddata)
        select an element randomly from a dictionary
        
        Parameters
                ddata : dictionary data
    
    selectRandomFromList(ldata)
        select an element randomly from a lis
        
        Parameters
                ldata : list data
    
    selectRandomSubListFromList(ldata, num)
        generates random sublist from a list without replacemment
        
        Parameters
                ldata : list data
                num : output list size
    
    selectRandomSubListFromListWithRepl(ldata, num)
        generates random sublist from a list with replacemment
        
        Parameters
                ldata : list data
                num : output list size
    
    setListRandomFromList(ldata, ldataRepl)
        sets some elents in the first list randomly with elements from the second list
        
        Parameters
                ldata : list data
                ldataRepl : list with replacement data
    
    shuffle(values, *numShuffles)
        in place shuffling with swap of pairs
        
        Parameters
                values : list data
                numShuffles : parameters for number of shuffles
    
    splitList(itms, numGr)
        splits a list into sub lists of approximately equal size, with items in sublists randomly chod=sen
        
        Parameters
                itms ; list of values           
                numGr : no of groups
    
    strListOrRangeToIntArray(line)
        int array from delim separated string or range
        
        Parameters
                line ; delemeter separated string
    
    strToFloatArray(line, delim=',')
        float array from delim separated string
        
        Parameters
                line ; delemeter separated string
    
    strToIntArray(line, delim=',')
        int array from delim separated string
        
        Parameters
                line ; delemeter separated string
    
    stripFileLines(filePath, offset)
        strips number of chars from both ends
        
        Parameters
                filePath : file path
                offset : offset from both ends of  line
    
    suppressStdout()
        suppress stdout
        
        Parameters
    
    swap(values, first, second)
        swap two elements
        
        Parameters
                values : list value
                first : first swap position
                second : second swap position
    
    swapBetweenLists(values1, values2)
        swap two elements between 2 lists
        
        Parameters
                values1 : first list of values
                values2 : second list of values
    
    tableSelFieldsFilter(tdata, columns)
        gets tabular data for selected columns 
        
        Parameters
                tdata : tabular data
                columns : column indexes
    
    takeFirst(elems)
        return fisrt item
        
        Parameters
                elems : list of data
    
    takeSecond(elems)
        return 2nd element
        
        Parameters
                elems : list of data
    
    takeThird(elems)
        returns 3rd element
        
        Parameters
                elems : list of data
    
    timeAlign(ts, unit)
        boundary alignment of time
        
        Parameters
                ts : time stamp in sec
                unit : unit of time
    
    toFloatList(values)
        convert to float list
        
        Parameters
                values : list data
    
    toIntFromBoolean(value)
        convert to int
        
        Parameters
                value : boolean value
    
    toIntList(values)
        convert to int list
        
        Parameters
                values : list data
    
    toStr(val, precision)
        converts any type to string     
        
        Parameters
                val : value
                precision ; precision for float value
    
    toStrFromList(values, precision, delim=',')
        converts list of any type to delim separated string
        
        Parameters
                values : list data
                precision ; precision for float value
                delim : delemeter
    
    toStrList(values, precision=None)
        convert to string list
        
        Parameters
                values : list data
                precision ; precision for float value
    
    typedValue(val, dtype=None)
        return typed value given string, discovers data type if not specified
        
        Parameters
                val : value
                dtype : data type
    
    weightedAverage(values, weights)
        calculates weighted average
        
        Parameters
                values : list of values
                weights : list of weights
    
    writeFloatListToFile(ldata, prec, filePath)
        writes float list to file, one value per line
        
        Parameters
                ldata : list data
                prec : precision
                filePath : file path
    
    writeStrListToFile(ldata, filePath, delem=',')
        writes list of dlem separated string or list of list of string to afile
        
        Parameters
                ldata : list data
                filePath : file path
                delim : delemeter


## Documentation for mlutil module

NAME
    matumizi.mlutil

DESCRIPTION
	Various utilities for ML application

CLASSES
    builtins.object
        CatLabelGenerator
        Configuration
        RollingStat
        ShiftedDataGenerator
        SupvLearningDataGenerator
    
    class CatLabelGenerator(builtins.object)
     |  CatLabelGenerator(catValues, delim)
     |  
     |  label generator for categorical variables
     |  
     |  Methods defined here:
     |  
     |  __init__(self, catValues, delim)
     |      initilizers
     |      
     |      Parameters
     |              catValues : dictionary of categorical values
     |              delim : delemeter
     |  
     |  getOrigLabels(self, indx)
     |      get original labels
     |      
     |      Parameters:
     |              indx : column index
     |  
     |  processRow(self, row)
     |      encode row categorical values
     |      
     |      Parameters:
     |              row : data row
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Configuration(builtins.object)
     |  Configuration(configFile, defValues, verbose=False)
     |  
     |  Configuration management. Supports default value, mandatory value and typed value.
     |  
     |  Methods defined here:
     |  
     |  __init__(self, configFile, defValues, verbose=False)
     |      initializer
     |      
     |      Parameters
     |              configFile : config file path
     |              defValues : dictionary of default values
     |              verbose : verbosity flag
     |  
     |  eitherOrIntConfig(self, firstName, secondName)
     |      returns one of two int parameters       
     |      
     |      Parameters
     |              firstName : first parameter name
     |              secondName : second parameter name
     |  
     |  eitherOrStringConfig(self, firstName, secondName)
     |      returns one of two string parameters    
     |      
     |      Parameters
     |              firstName : first parameter name
     |              secondName : second parameter name
     |  
     |  getBooleanConfig(self, name)
     |      #get boolean param
     |      
     |      Parameters
     |              name : config param name
     |  
     |  getFloatConfig(self, name)
     |      get float param
     |      
     |      Parameters
     |              name : config param name
     |  
     |  getFloatListConfig(self, name, delim=',')
     |      get float list param
     |      
     |      Parameters
     |              name : config param name
     |              delim : delemeter
     |  
     |  getIntConfig(self, name)
     |      get int param
     |      
     |      Parameters
     |              name : config param name
     |  
     |  getIntListConfig(self, name, delim=',')
     |      get int list param
     |      
     |      Parameters
     |              name : config param name
     |              delim : delemeter
     |  
     |  getStringConfig(self, name)
     |      get string param
     |      
     |      Parameters
     |              name : config param name
     |  
     |  getStringListConfig(self, name, delim=',')
     |      get string list param
     |      
     |      Parameters
     |              name : config param name
     |              delim : delemeter
     |  
     |  handleDefault(self, name)
     |      handles default
     |      
     |      Parameters
     |              name : config param name
     |  
     |  isDefault(self, name)
     |      true if the value is default    
     |      
     |      Parameters
     |              name : config param name
     |  
     |  isNone(self, name)
     |      true is value is None   
     |      
     |      Parameters
     |              name : config param name
     |  
     |  override(self, configFile)
     |      over ride configuration from file
     |      
     |      Parameters
     |              configFile : override config file path
     |  
     |  setParam(self, name, value)
     |      override individual configuration
     |      
     |      Parameters
     |              name : config param name
     |              value : config param value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class RollingStat(builtins.object)
     |  RollingStat(wsize)
     |  
     |  stats for rolling windowt
     |  
     |  Methods defined here:
     |  
     |  __init__(self, wsize)
     |      initializer
     |      
     |      Parameters
     |              wsize : window size
     |  
     |  add(self, value)
     |      add a value
     |      
     |      Parameters
     |              value : value to add
     |  
     |  getSize(self)
     |      return window size
     |  
     |  getStat(self)
     |      get rolling window mean and std deviation
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class ShiftedDataGenerator(builtins.object)
     |  ShiftedDataGenerator(types, tdata, addFact, multFact)
     |  
     |  transforms data for distribution shift
     |  
     |  Methods defined here:
     |  
     |  __init__(self, types, tdata, addFact, multFact)
     |      initializer
     |      
     |      Parameters
     |              types data types
     |              tdata : 2D array
     |              addFact ; factor for data shift
     |              multFact ; factor for data scaling
     |  
     |  transform(self, tdata)
     |      linear transforms data to create  distribution shift with random shift and scale
     |      
     |      Parameters
     |              types : data types
     |  
     |  transformSpecified(self, tdata, sshift, scale)
     |      linear transforms data to create  distribution shift shift specified shift and scale
     |      
     |      Parameters
     |              types : data types
     |              sshift : shift factor
     |              scale : scale factor
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SupvLearningDataGenerator(builtins.object)
     |  SupvLearningDataGenerator(configFile)
     |  
     |  data generator for supervised learning
     |  
     |  Methods defined here:
     |  
     |  __init__(self, configFile)
     |      initilizers
     |      
     |      Parameters
     |              configFile : config file path
     |  
     |  catFe(self, i, cv, ft, feCatDist)
     |      generate categorical feature
     |      
     |      Parameters
     |              i : col index
     |              cv : class value
     |              ft : field data type
     |              feCatDist : cat value distribution
     |  
     |  genClassifierData(self)
     |      generates classifier data
     |  
     |  numFeToStr(self, fv, ft, prec)
     |      nummeric feature value to string
     |      
     |      Parameters
     |              fv : field value
     |              ft : field data type
     |              prec : precision
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS
    
    asNumpyArray(data)
        converts to numpy array
        
        Parameters
                data  : array
    
    binaryEcodeCategorical(values, value)
        one hot binary encoding 
        
        Parameters
                values : list of values
                value : value to be replaced with 1
    
    blockShuffle(data, blockSize)
        block shuffle   
        
        Parameters
                data : list data
                blockSize : block size
    
    cosineDistance(x, y)
        cosine distance
        
        Parameters
                x : first vector
                y : second fvector
    
    cosineSimilarity(x, y)
        cosine similarity
        
        Parameters
                x : first vector
                y : second fvector
    
    createAllOneHotVec(size)
        create all one hot vectors
        
        Parameters
                size : vector size and no of vectors
    
    createLabeledSeq(filePath, delim, index, tw)
        Creates feature, label pair from 1D sequence data in file       
        
        Parameters
                filePath : file path
                delim : delemeter
                index : column index
                tw : no of features
    
    createOneHotVec(size, indx=-1)
        random one hot vector
        
        Parameters
                size : vector size
                indx : one hot position
    
    
    difference(data, interval=1)
        takes difference in time series data
        
        Parameters
                data :list data
                interval : interval for difference
    
    digammaFun(n)
        figamma function
        
        Parameters
                n : number
    
    euclideanDistance(x, y)
        euclidean distance
        
        Parameters
                x : first vector
                y : second fvector
    
    
    extrColumns(arr, columns)
        extracts columns
        
        Parameters
                arr : 2D array
                columns : columns
    
    fileSelFieldSubSeqModifierGen(filePath, column, offset, seqLen, modifier, precision, delim=',')
        file record generator that superimposes given data in the specified segment of a column
        
        Parameters
                filePath ; file path
                column : column index 
                offset : offset into column values
                seqLen : length of subseq
                modifier : data to be superimposed either list or a sampler object
                precision : floating point precision
                delim : delemeter
    
     
    fromMultDimSeqToTabular(data, inpSize, seqLen)
        Input shape (nrow, inpSize * seqLen) output shape(nrow * seqLen, inpSize)
        
        Parameters
                data : 2D array
                inpSize : each input size in sequence
                seqLen : sequence length
    
    fromTabularToMultDimSeq(data, inpSize, seqLen)
        Input shape (nrow * seqLen, inpSize)   output  shape (nrow, inpSize * seqLen) 
        
        Parameters
                data : 2D array
                inpSize : each input size in sequence
                seqLen : sequence length
    
    genAlmostUniformDistr(size, nswap=50)
        generate probability distribution
        
        Parameters
                size : distr size
                nswap : no of mass swaps
    
    generateBinDistribution(size, ntrue)
        generate binary array with some elements set to 1
        
        Parameters
                size : distr size
                ntrue : no of true values
    
    getDataPartitions(tdata, types, columns=None)
        partitions data with the given columns and random split point defined with predicates
        
        Parameters
                tdata : 2D array
                types : data typers
                columns : column indexes
    
    harmonicNum(n)
        harmonic number
        
        Parameters
                n : number
    
    jaccardSimilarity(x, y, wx=1.0, wy=1.0)
        jaccard similarity
        
        Parameters
                x : first vector
                y : second fvector
                wx : weight for x
                wy : weight for y
    
    jaccardSimilarityX(x, y)
        jaccard similarity
        
        Parameters
                x : first vector
                y : second fvector
    
    levenshteinSimilarity(s1, s2)
        Levenshtein similarity for strings
        
        Parameters
                sx : first string
                sy : second string
    
    loadDataFile(file, delim, cols, colIndices)
        loads delim separated file and extracts columns
        
        Parameters
                file : file path
                delim : delemeter
                cols : columns to use from file
                colIndices ; columns to extract
    
    loadFeatDataFile(file, delim, cols)
        loads delim separated file and extracts columns
        
        Parameters
                file : file path
                delim : delemeter
                cols : columns to use from file
    
    manhattanDistance(x, y)
        manhattan distance
        
        Parameters
                x : first vector
                y : second fvector
    
    minkowskiDistance(x, y, pValue)
        minkowski distance
        
        Parameters
                x : first vector
                y : second fvector
                pValue : power factor
    
    mutBinaryDistr(distr, nmut)
        mutate binary distribution
        
        Parameters
                distr : distr
                nmut : no of mutations
    
    mutDistr(distr, shift, nswap=50)
        mutates a probability distribution
        
        Parameters
                distr distribution
                shift : amount of shift for swap
                nswap : no of mass swaps
    
    norm(values, po=2)
        norm
        
        Parameters
                values : list of values
                po : power
    
    normalizeMatrix(data, norm, axis=1)
        normalized each row of the matrix
        
        Parameters
                data : 2D data
                nporm : normalization method
                axis : row or column
    
    nthRoot(value, nRoot)
        nth root
        
        Parameters
                value : data value
                nRoot : root
    
    perfMetric(metric, yActual, yPred, clabels=None)
        predictive model accuracy metric
        
        Parameters
                metric : accuracy metric
                yActual : actual values array
                yPred : predicted values array
                clabels : class labels
    
    randomWalk(size, start, lowStep, highStep)
        random walk     
        
        Parameters
                size : list data
                start : initial position
                lowStep : step min
                highStep : step max
    
    scaleData(data, method)
        scales feature data column wise
        
        Parameters
                data : 2D array
                method : scaling method
    
    scaleDataWithParams(data, method, scParams)
        scales feature data column wise
        
        Parameters
                data : 2D array
                method : scaling method
                scParams : scaling parameters
    
    scaleMinMax(rdata, minMax)
        scales feature data column wise using min max values for each field
        
        Parameters
                rdata : data array
                minMax : ni, max and range for each column
    
    scaleMinMaxTabData(tdata, minMax)
        for tabular scales feature data column wise using min max values for each field
        
        Parameters
                tdata : 2D array
                minMax : ni, max and range for each column
    
    shuffle(data, numShuffle)
        shuffle data by randonm swapping
        
        Parameters
                data : list data
                numShuffle : no of pairwise swaps
    
    
    squareRooted(x)
        square root of sum square
        
        Parameters
                x : data vector
    
    standardizeMatrix(data, axis=0)
        standardizes each column of the matrix with mean and std deviation
        
        Parameters
                data : 2D data
                axis : row or column
    
    subSample(featData, clsData, subSampleRate, withReplacement)
        subsample feature and class label data  
        
        Parameters
                featData : 2D array of feature data
                clsData : arrray of class labels
                subSampleRate : fraction to be sampled
                withReplacement : true if sampling with replacement
    
## Documentation for sampler module

NAME
    matumizi.sampler

DESCRIPTION
Sampling form various distributions
 
CLASSES
    builtins.object
        AncestralSampler
        BernoulliTrialSampler
        CategoricalRejectSampler
        ClusterSampler
        CumDistr
        DiscreteRejectSampler
        DistrMixtureSampler
        ExponentialSampler
        GammaSampler
        GaussianRejectSampler
        JointNonParamRejectSampler
        JointNormalSampler
        LogNormalSampler
        MetropolitanSampler
        MultiVarNormalSampler
        NonParamRejectSampler
        NormalSampler
        NormalSamplerWithTrendCycle
        ParetoSampler
        PermutationSampler
        PoissonSampler
        SpikeyDataSampler
        TriangularRejectSampler
        UniformCategoricalSampler
        UniformNumericSampler
    
    class AncestralSampler(builtins.object)
     |  AncestralSampler(parentDistr, childDistr, numChildren)
     |  
     |  ancestral sampler using conditional distribution
     |  
     |  Methods defined here:
     |  
     |  __init__(self, parentDistr, childDistr, numChildren)
     |      initializer
     |      
     |      Parameters
     |              parentDistr : parent distr
     |              childDistr : childdren distribution dictionary
     |              numChildren : no of children
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class BernoulliTrialSampler(builtins.object)
     |  BernoulliTrialSampler(pr)
     |  
     |  bernoulli trial sampler return True or False
     |  
     |  Methods defined here:
     |  
     |  __init__(self, pr)
     |      initializer
     |      
     |      Parameters
     |              pr : probability
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class CategoricalRejectSampler(builtins.object)
     |  CategoricalRejectSampler(*values)
     |  
     |  non parametric sampling for categorical attributes using given distribution based 
     |  on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, *values)
     |      initializer
     |      
     |      Parameters
     |              values : list of tuples which contains a categorical value and the corresponsding distr value
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class ClusterSampler(builtins.object)
     |  ClusterSampler(clusters, *clustDistr)
     |  
     |  sample cluster and then sample member of sampled cluster
     |  
     |  Methods defined here:
     |  
     |  __init__(self, clusters, *clustDistr)
     |      initializer
     |      
     |      Parameters
     |              clusters : dictionary clusters
     |              clustDistr : distr for clusters
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class CumDistr(builtins.object)
     |  CumDistr(data, numBins=None)
     |  
     |  cumulative distr
     |  
     |  Methods defined here:
     |  
     |  __init__(self, data, numBins=None)
     |      initializer
     |      
     |      Parameters
     |              data : array
     |              numBins : no of bins
     |  
     |  getDistr(self, value)
     |      get cumulative distribution
     |      
     |      Parameters
     |              value : value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class DiscreteRejectSampler(builtins.object)
     |  DiscreteRejectSampler(xmin, xmax, step, *values)
     |  
     |  non parametric sampling for discrete values  using given distribution based 
     |  on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, xmin, xmax, step, *values)
     |      initializer
     |      
     |      Parameters
     |              xmin : min  value
     |              xmax : max  value
     |              step : discrete step
     |              values : distr values
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class DistrMixtureSampler(builtins.object)
     |  DistrMixtureSampler(mixtureWtDistr, *compDistr)
     |  
     |  distr mixture sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mixtureWtDistr, *compDistr)
     |      initializer
     |      
     |      Parameters
     |              mixtureWtDistr : sampler that returns index into sampler list
     |              compDistr : sampler list
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class ExponentialSampler(builtins.object)
     |  ExponentialSampler(rateOccur, maxSamp=None)
     |  
     |  returns interval between events
     |  
     |  Methods defined here:
     |  
     |  __init__(self, rateOccur, maxSamp=None)
     |      initializer
     |      
     |      Parameters
     |              rateOccur : rate of occurence
     |              maxSamp : max limit on interval
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class GammaSampler(builtins.object)
     |  GammaSampler(shape, scale)
     |  
     |  pareto sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, shape, scale)
     |      initializer
     |      
     |      Parameters
     |              shape : shape
     |              scale : scale
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class GaussianRejectSampler(builtins.object)
     |  GaussianRejectSampler(mean, stdDev)
     |  
     |  gaussian sampling based on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mean, stdDev)
     |      initializer
     |      
     |      Parameters
     |              mean : mean
     |              stdDev : std deviation
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  sampleAsIntValue(self)
     |      sample as int value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class JointNonParamRejectSampler(builtins.object)
     |  JointNonParamRejectSampler(xmin, xbinWidth, xnbin, ymin, ybinWidth, ynbin, *values)
     |  
     |  non parametric sampling using given distribution based on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, xmin, xbinWidth, xnbin, ymin, ybinWidth, ynbin, *values)
     |      initializer
     |      
     |      Parameters
     |              xmin : min  value for x
     |              xbinWidth : bin width for x
     |              xnbin : no of bins for x
     |              ymin : min  value for y
     |              ybinWidth : bin width for y
     |              ynbin : no of bins for y
     |              values : distr values
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class JointNormalSampler(builtins.object)
     |  JointNormalSampler(*values)
     |  
     |  joint normal sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, *values)
     |      initializer
     |      
     |      Parameters
     |              values : 2 mean values followed by 4 values for covar matrix
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class LogNormalSampler(builtins.object)
     |  LogNormalSampler(mean, stdDev)
     |  
     |  log normal sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mean, stdDev)
     |      initializer
     |      
     |      Parameters
     |              mean : mean
     |              stdDev : std deviation
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class MetropolitanSampler(builtins.object)
     |  MetropolitanSampler(propStdDev, min, binWidth, values)
     |  
     |  metropolitan sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, propStdDev, min, binWidth, values)
     |      initializer
     |      
     |      Parameters
     |              propStdDev : proposal distr std dev
     |              min : min domain value for target distr
     |              binWidth : bin width
     |              values : target distr values
     |  
     |  initialize(self)
     |      initialize
     |  
     |  proposalSample(self, skip)
     |      sample from proposal distribution
     |      
     |      Parameters
     |              skip : no of samples to skip
     |  
     |  sample(self)
     |      samples value
     |  
     |  samplePropsal(self)
     |      sample from proposal distr
     |  
     |  setGlobalProposalDistr(self, globPropStdDev, proposalChoiceThreshold)
     |      set custom proposal distribution
     |      
     |      Parameters
     |              globPropStdDev : global proposal distr std deviation
     |              proposalChoiceThreshold : threshold for using global proposal distribution
     |  
     |  setMixtureProposal(self, globPropStdDev, mixtureThreshold)
     |      mixture proposal
     |      
     |      Parameters
     |              globPropStdDev : global proposal distr std deviation
     |              mixtureThreshold : threshold for using global proposal distribution
     |  
     |  setProposalDistr(self, propsalDistr)
     |      set custom proposal distribution
     |      
     |      Parameters
     |              propsalDistr : proposal distribution
     |  
     |  subSample(self, skip)
     |      sub sample
     |      
     |      Parameters
     |              skip : no of samples to skip
     |  
     |  targetSample(self, nextSample)
     |      target sample
     |      
     |      Parameters
     |              nextSample : proposal distr sample
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class MultiVarNormalSampler(builtins.object)
     |  MultiVarNormalSampler(numVar, *values)
     |  
     |  muti variate normal sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, numVar, *values)
     |      initializer
     |      
     |      Parameters
     |              numVar : no of variables
     |              values : numVar mean values followed by numVar x numVar values for covar matrix
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class NonParamRejectSampler(builtins.object)
     |  NonParamRejectSampler(xmin, binWidth, *values)
     |  
     |  non parametric sampling using given distribution based on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, xmin, binWidth, *values)
     |      initializer
     |      
     |      Parameters
     |              xmin : min  value
     |              binWidth : bin width
     |              values : distr values
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  sampleAsFloat(self)
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class NormalSampler(builtins.object)
     |  NormalSampler(mean, stdDev)
     |  
     |  normal sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mean, stdDev)
     |      initializer
     |      
     |      Parameters
     |              mean : mean
     |              stdDev : std deviation
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  sampleAsIntValue(self)
     |      set True to sample as int
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class NormalSamplerWithTrendCycle(builtins.object)
     |  NormalSamplerWithTrendCycle(mean, stdDev, dmean, cycle, step=1)
     |  
     |  normal sampler with cycle and trend
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mean, stdDev, dmean, cycle, step=1)
     |      initializer
     |      
     |      Parameters
     |              mean : mean
     |              stdDev : std deviation
     |              dmean : trend delta
     |              cycle : cycle values wrt base mean
     |              step : adjustment step for cycle and trend
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class ParetoSampler(builtins.object)
     |  ParetoSampler(mode, shape)
     |  
     |  pareto sampler
     |  
     |  Methods defined here:
     |  
     |  __init__(self, mode, shape)
     |      initializer
     |      
     |      Parameters
     |              mode : mode
     |              shape : shape
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class PermutationSampler(builtins.object)
     |  permutation sampler by shuffling a list
     |  
     |  Methods defined here:
     |  
     |  __init__(self)
     |      initialize
     |  
     |  sample(self)
     |      sample new permutation
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  createSamplerWithRange(minv, maxv, *numShuffles)
     |      creator with ramge min and max
     |      
     |      Parameters
     |              minv : min of range
     |              maxv : max of range
     |              numShuffles : no of shuffles or range of no of shuffles
     |  
     |  createSamplerWithValues(values, *numShuffles)
     |      creator with values
     |      
     |      Parameters
     |              values : list data
     |              numShuffles : no of shuffles or range of no of shuffles
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class PoissonSampler(builtins.object)
     |  PoissonSampler(rateOccur, maxSamp)
     |  
     |  poisson sampler returns number of events
     |  
     |  Methods defined here:
     |  
     |  __init__(self, rateOccur, maxSamp)
     |      initializer
     |      
     |      Parameters
     |              rateOccur : rate of occurence
     |              maxSamp : max limit on no of samples
     |  
     |  calculatePr(self, numOccur)
     |      calulates probability
     |      
     |      Parameters
     |              numOccur : no of occurence
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SpikeyDataSampler(builtins.object)
     |  SpikeyDataSampler(intvMean, intvScale, distr, spikeValueMean, spikeValueStd, spikeMaxDuration, baseValue=0)
     |  
     |  samples spikey data
     |  
     |  Methods defined here:
     |  
     |  __init__(self, intvMean, intvScale, distr, spikeValueMean, spikeValueStd, spikeMaxDuration, baseValue=0)
     |      initializer
     |      
     |      Parameters
     |              intvMean : interval mean
     |              intvScale : interval std dev
     |              distr : type of distr for interval
     |              spikeValueMean : spike value mean
     |              spikeValueStd : spike value std dev
     |              spikeMaxDuration : max duration for spike
     |              baseValue : base or offset value
     |  
     |  sample(self)
     |      sample new value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class TriangularRejectSampler(builtins.object)
     |  TriangularRejectSampler(xmin, xmax, vertexValue, vertexPos=None)
     |  
     |  non parametric sampling using triangular distribution based on rejection sampling
     |  
     |  Methods defined here:
     |  
     |  __init__(self, xmin, xmax, vertexValue, vertexPos=None)
     |      initializer
     |      
     |      Parameters
     |              xmin : min  value
     |              xmax : max  value
     |              vertexValue : distr value at vertex
     |              vertexPos : vertex pposition
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class UniformCategoricalSampler(builtins.object)
     |  UniformCategoricalSampler(cvalues)
     |  
     |  uniform sampler for categorical values
     |  
     |  Methods defined here:
     |  
     |  __init__(self, cvalues)
     |      initializer
     |      
     |      Parameters
     |              cvalues : categorical value list
     |  
     |  isNumeric(self)
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class UniformNumericSampler(builtins.object)
     |  UniformNumericSampler(minv, maxv)
     |  
     |  uniform sampler for numerical values
     |  
     |  Methods defined here:
     |  
     |  __init__(self, minv, maxv)
     |      initializer
     |      
     |      Parameters
     |              minv : min value
     |              maxv : max value
     |  
     |  isNumeric(self)
     |      returns true
     |  
     |  sample(self)
     |      samples value
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS

    addNoiseCat(value, values, noise)
        add noise to categorical value i.e with some probability change value
        
        Parameters
                value : cat value
                values : cat values
                noise : noise level fraction
    
    addNoiseNum(value, sampler)
        add noise to numeric value
        
        Parameters
                value : base value
                sampler : sampler for noise
    
    createSampler(data)
        create sampler
        
        Parameters
                data : sampler description
    
    distrUniformWithRanndom(total, numItems, noiseLevel)
        uniformly distribute with some randomness and preserves total
        
        Parameters
                total : total count
                numItems : no of bins
                noiseLevel : noise level fraction
    
    isEventSampled(threshold, maxv=100)
        sample event which occurs if sampled below threshold
        
        Parameters
                threshold : threshold for sampling
                maxv : maximum values
    
    minLimit(val, minv)
        min limit
        
        Parameters
                val : value
                minv : min limit
    
    randIndex(lData)
        random index of a list
        
        Parameters
                lData : list data
    
    randomFloat(low, high)
        sample float within range
        
        Parameters
                low : low valuee
                high : high valuee
    
    randomInt(minv, maxv)
        sample int within range
        
        Parameters
                minv : low valuee
                maxv : high valuee
    
    randomNormSampled(mean, sd)
        sample float from normal
        
        Parameters
                mean : mean
                sd : std deviation
    
    randomNormSampledList(mean, sd, size)
        sample float list from normal 
        
        Parameters
                mean : mean
                sd : std deviation
                size : size of list to be returned
    
    randomSampledList(sampler, size)
        sample list from given sampler 
        
        Parameters
                sampler : sampler object
                size : size of list to be returned
    
    randomUniformSampled(low, high)
        sample float within range
        
        Parameters
                low : low value
                high : high value
    
    randomUniformSampledList(low, high, size)
        sample floats within range to create list
        
        Parameters
                low : low value
                high : high value
                size ; size of list to be returned
    
    rangeLimit(val, minv, maxv)
        range limit
        
        Parameters
                val : value
                minv : min limit
                maxv : max limit
    
    sampleBinaryEvents(events, probPercent)
        sample binary events
        
        Parameters
                events : two events
                probPercent : probability as percentage
    
    sampleFloatFromBase(value, dev)
        sample float wrt base
        
        Parameters
                value : base value
                dev : deviation
    
    sampleFromBase(value, dev)
        sample int wrt base
        
        Parameters
                value : base value
                dev : deviation
    
    sampleUniform(minv, maxv)
        sample int within range
        
        Parameters
                minv ; int min limit
                maxv : int max limit
    
    sampleWithReplace(data, sampSize)
        sample with replacement
        
        Parameters
                data : array
                sampSize : sample size


## Documentation for stats module

NAME
    matumizi.stats

DESCRIPTION
Statistical utility

CLASSES
    builtins.object
        CatHistogram
        Histogram
        RunningStat
        SlidingWindowStat
    
    class CatHistogram(builtins.object)
     |  Methods defined here:
     |  
     |  __init__(self)
     |      initializer
     |  
     |  add(self, value)
     |      adds a value to a bin
     |      
     |      Parameters
     |              x : x value
     |  
     |  getDistr(self)
     |      get distribution
     |  
     |  getEntropy(self)
     |      get entropy
     |  
     |  getMode(self)
     |      get mode
     |  
     |  getUniqueValues(self)
     |      get unique values
     |  
     |  normalize(self)
     |      normalize
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class Histogram(builtins.object)
     |  Histogram(min, binWidth)
     |  
     |  Methods defined here:
     |  
     |  __init__(self, min, binWidth)
     |      initializer
     |      
     |              Parameters
     |                      min : min x
     |                      binWidth : bin width
     |  
     |  add(self, value)
     |      adds a value to a bin
     |      
     |              Parameters
     |                      value : value
     |  
     |  boundedValue(self, x)
     |      return x bounde by min and max  
     |      
     |              Parameters
     |                      x : x value
     |  
     |  cumDistr(self)
     |      cumulative dists
     |  
     |  cumValue(self, x)
     |      return a cumulative bin value   
     |      
     |              Parameters
     |                      x : x value
     |  
     |  getMinMax(self)
     |      returns x min and x max
     |  
     |  initialize(self)
     |      set y values to 0
     |  
     |  max(self)
     |      return max bin value
     |  
     |  normalize(self)
     |      normalize  bin counts
     |  
     |  percentile(self, percent)
     |      return value corresponding to a percentile
     |      
     |              Parameters
     |                      percent : percentile value
     |  
     |  value(self, x)
     |      return a bin value      
     |      
     |              Parameters
     |                      x : x value
     |  
     |  ----------------------------------------------------------------------
     |  Class methods defined here:
     |  
     |  createInitialized(min, binWidth, values) from builtins.type
     |      create histogram instance
     |      
     |              Parameters
     |                      min : min x
     |                      binWidth : bin width
     |                      values : y values
     |  
     |  createUninitialized(min, max, binWidth) from builtins.type
     |      create histogram instance with no y values
     |      
     |              Parameters
     |                      min : min x
     |                      max : max x
     |                      binWidth : bin width
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class RunningStat(builtins.object)
     |  running stat class
     |  
     |  Methods defined here:
     |  
     |  __init__(self)
     |      initializer
     |  
     |  add(self, value)
     |      adds new value
     |      
     |      Parameters
     |              value : value to add
     |  
     |  addGetStat(self, value)
     |      calculate mean and std deviation with new value added
     |      
     |      Parameters
     |              value : value to add
     |  
     |  getCount(self)
     |      return count
     |  
     |  getStat(self)
     |      return mean and std deviation
     |  
     |  getState(self)
     |      return state
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  create(count, sum, sumSq)
     |      creates iinstance       
     |      
     |              Parameters
     |                      sum : sum of values
     |                      sumSq : sum of valure squared
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class SlidingWindowStat(builtins.object)
     |  sliding window stats
     |  
     |  Methods defined here:
     |  
     |  __init__(self)
     |      initializer
     |  
     |  add(self, value)
     |      adds new value
     |      
     |      Parameters
     |              value : value to add
     |  
     |  addGetStat(self, value)
     |      calculate mean and std deviation with new value added
     |  
     |  getCount(self)
     |      return count
     |  
     |  getCurSize(self)
     |      return count
     |  
     |  getStat(self)
     |      calculate mean and std deviation
     |  
     |  getState(self)
     |      return state
     |  
     |  ----------------------------------------------------------------------
     |  Static methods defined here:
     |  
     |  create(values, sum, sumSq)
     |      creates iinstance       
     |      
     |              Parameters
     |                      sum : sum of values
     |                      sumSq : sum of valure squared
     |  
     |  createEmpty(count)
     |      creates iinstance       
     |      
     |              Parameters
     |                      count : count of values
     |  
     |  initialize(values)
     |      creates iinstance       
     |      
     |              Parameters
     |                      values : list of values
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)

FUNCTIONS

    basicStat(ldata)
        mean and std dev
        
        Parameters
                ldata : list of values
    
    getFileColumnStat(filePath, col, delem=',')
        gets stats for a file column
        
        Parameters
                filePath : file path
                col : col index
                delem : field delemter


## Documentation for daexp module

Help on module matumizi.daexp in matumizi:

NAME
    matumizi.daexp

DESCRIPTION
    Data exploration

CLASSES
    builtins.object
        DataExplorer
        DataSetMetaData
    
    class DataExplorer(builtins.object)
     |  DataExplorer(verbose=True)
     |  
     |  various data exploration functions
     |  
     |  Methods defined here:
     |  
     |  __init__(self, verbose=True)
     |      initialize
     |      
     |      Parameters
     |              verbose : True for verbosity
     |  
     |  addDataFrameBinaryData(self, filePath, *columns)
     |      add binary columns from a data frame
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  addDataFrameCatData(self, df, *columns)
     |      add categorical columns from a data frame
     |      
     |      Parameters
     |              df : data frame with data
     |              columns : indexes followed by column names or column names
     |  
     |  addDataFrameData(self, df, numeric, *columns)
     |      add columns from a data frame
     |      
     |      Parameters
     |              df : data frame with data
     |              numeric : True if numeric False in binary
     |              columns : indexes followed by column names or column names
     |  
     |  addDataFrameNumericData(self, filePath, *columns)
     |      add numeric columns from a data frame
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  addFileBinaryData(self, filePath, *columns)
     |      add binary columns from a file
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  addFileCatData(self, filePath, *columns)
     |      add categorical columns from a file
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  addFileData(self, filePath, numeric, *columns)
     |      add columns from a file
     |      
     |      Parameters
     |              filePath : path of file with data
     |              numeric : True if numeric False in binary
     |              columns : indexes followed by column names or column names
     |  
     |  addFileNumericData(self, filePath, *columns)
     |      add numeric columns from a file
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  addListBinaryData(self, ds, name)
     |      add binary data from a list
     |      
     |      Parameters
     |              ds : list with data
     |              name : name of data set
     |  
     |  addListCatData(self, ds, name)
     |      add categorical list data
     |      
     |      Parameters
     |              ds : list with data
     |              name : name of data set
     |  
     |  addListData(self, ds, numeric, name)
     |      adds list data
     |      
     |      Parameters
     |              ds : list with data
     |              numeric : True if numeric False in binary
     |              name : name of data set
     |  
     |  addListNumericData(self, ds, name)
     |      add numeric data from a list
     |      
     |      Parameters
     |              ds : list with data
     |              name : name of data set
     |  
     |  addNote(self, ds, note)
     |      get data
     |      
     |      Parameters
     |              ds : data set name or list or numpy array with data
     |              note: note text
     |  
     |  approxEntropy(self, ds, m, r)
     |      gets apprx entroty of time series (ref: wikipedia)
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              m:  length of compared run of data
     |              r: filtering level
     |  
     |  deTrend(self, ds, trend, doPlot=False)
     |      de trend
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              ternd : trend data
     |              doPlot: true if plotting needed
     |  
     |  ensureSameSize(self, dlist)
     |      ensures all data sets are of same size
     |      
     |      Parameters
     |              dlist : data source list
     |  
     |  fitLinearReg(self, dsx, ds, doPlot=False)
     |      fit  linear regression 
     |      
     |      Parameters
     |              dsx: x data set name or None
     |              ds: data set name or list or numpy array
     |              doPlot: true if plotting needed
     |  
     |  fitSiegelRobustLinearReg(self, ds, doPlot=False)
     |      siegel robust linear regression fit based on median
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              doPlot: true if plotting needed
     |  
     |  fitTheilSenRobustLinearReg(self, ds, doPlot=False)
     |      thiel sen  robust linear fit regression based on median
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              doPlot: true if plotting needed
     |  
     |  getAllNumMutualInfo(self, ds1, ds2, nbins=20)
     |      get mutual information for both numeric data
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              nbins: num of bins
     |  
     |  getAnovaCorr(self, ds1, ds2, grByCol, sigLev=0.05)
     |      anova correlation for  numerical categorical    
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              grByCol : group by column
     |              sigLev: statistical significance level
     |  
     |  getAnyData(self, ds)
     |      get any data
     |      
     |      Parameters
     |              ds : data set name or list  with data
     |  
     |  getAutoCorr(self, ds, lags, alpha=0.05)
     |      gets auts correlation
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              lags: num of lags
     |              alpha: confidence level
     |  
     |  getCatAllCharCounts(self, ds)
     |      gets alphabetic, numeric and special char count list
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatAlphaCharCountStats(self, ds)
     |      gets alphabetic char count stats
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatAlphaCharCounts(self, ds)
     |      gets alphabetic char count list
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatAlphaNumValueCounts(self, ds)
     |      gets alpha numeric value count
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatAlphaValueCounts(self, ds)
     |      gets alphabetic value count
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatCharCountStats(self, ds, ch)
     |      gets specified char ocuurence count stats
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              ch : character
     |  
     |  getCatData(self, ds)
     |      get categorical data
     |      
     |      Parameters
     |              ds : data set name or list  with data
     |  
     |  getCatFldLenStats(self, ds)
     |      gets field length stats
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatNumCharCountStats(self, ds)
     |      gets numeric char count stats
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatNumCharCounts(self, ds)
     |      gets numeric char count list
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatNumValueCounts(self, ds)
     |      gets numeric value count
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatSpecialCharCountStats(self, ds)
     |      gets special char count stats
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatSpecialCharCounts(self, ds)
     |      gets special char count list
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getCatUniqueValueCounts(self, ds, maxCnt=10)
     |      gets unique categorical values and counts
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              maxCnt: max value count pairs to return
     |  
     |  getChiSqCorr(self, ds1, ds2, sigLev=0.05)
     |      chi square correlation for  categorical data pair
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  getConTab(self, ds1, ds2)
     |      get contingency table for categorical data pair
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |  
     |  getCondMutInfoMaxFeatures(self, fdst, tdst, nfeatures, nbins=20)
     |      get top n features based on condition mutual information maximization algorithm
     |      
     |      Parameters
     |              fdst: list of pair of data set name or list or numpy array and data type
     |              tdst: target data set name or list or numpy array and data type (cat for classification num for regression)
     |              nfeatures : desired no of features
     |              nbins : no of bins for numerical data
     |  
     |  getCondMutualInfo(self, dst, nbins=20)
     |      get conditional  mutiual information between 2 data sets,any combination numerical and categorical
     |      
     |      Parameters
     |              dst : data source , data type, data source , data type, data source , data type
     |              nbins : num of bins
     |  
     |  getCovar(self, *dsl)
     |      gets covariance
     |      
     |      Parameters
     |              dsl: list of data set name or list or numpy array
     |  
     |  getCrossCorr(self, ds1, ds2)
     |      gets cross correlation
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |  
     |  getCumFreqDistr(self, ds, nbins=20)
     |      get cumulative freq distribution
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              nbins: num of bins
     |  
     |  getDataType(self, col)
     |      get data type 
     |      
     |      Parameters
     |              col : contains data array like
     |  
     |  getDiffSdNoisiness(self, ds)
     |      get noisiness based on std dev of first order difference
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getDifference(self, ds, order, doPlot=False)
     |      gets difference of given order
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              order: order of difference
     |              doPlot : True for plot
     |  
     |  getEntropy(self, ds, nbins=20)
     |      get entropy
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              nbins: num of bins
     |  
     |  getExtremeValue(self, ds, ensamp, nsamp, polarity, doPlotDistr, nbins=20)
     |      get extreme values
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              ensamp: num of samples for extreme values
     |              nsamp: num of samples
     |              polarity: max or min
     |              doPlotDistr: plot distr
     |              nbins: num of bins
     |  
     |  getFourierTransform(self, ds)
     |      gets fast fourier transform
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getFreqDistr(self, ds, nbins=20)
     |      get histogram
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              nbins: num of bins
     |  
     |  getGausianMixture(self, ncomp, cvType, ninit, *dsl)
     |      finds gaussian mixture parameters
     |      
     |      Parameters
     |              ncomp : num of gaussian componenets
     |              cvType : co variance type
     |              ninit: num of intializations
     |              dsl: list of data set name or list or numpy array
     |  
     |  getGreaterThanValues(self, ds, cvalue)
     |      gets values greater than given value
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              cvalue: condition value
     |  
     |  getGroupByData(self, ds, gds, gdtypeCat, numBins=20)
     |      group by 
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              gds: group by data set name or list or numpy array
     |              gdtpe : group by data type
     |  
     |  getHurstExp(self, ds, kind, doPlot=True)
     |      gets Hurst exponent of time series
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              kind: kind of data change, random_walk, price
     |              doPlot: True for plot
     |  
     |  getInteractCapFeatures(self, fdst, tdst, nfeatures, nbins=20)
     |      get top n features based on interaction capping algorithm
     |      
     |      Parameters
     |              fdst: list of pair of data set name or list or numpy array and data type
     |              tdst: target data set name or list or numpy array and data type (cat for classification num for regression)
     |              nfeatures : desired no of features
     |              nbins : no of bins for numerical data
     |  
     |  getJointMutInfoFeatures(self, fdst, tdst, nfeatures, nbins=20)
     |      get top n features based on joint mutual infoormation   algorithm
     |      
     |      Parameters
     |              fdst: list of pair of data set name or list or numpy array and data type
     |              tdst: target data set name or list or numpy array and data type (cat for classification num for regression)
     |              nfeatures : desired no of features
     |              nbins : no of bins for numerical data
     |  
     |  getKendalRankCorr(self, ds1, ds2, sigLev=0.05)
     |      kendall’s tau, a correlation measure for ordinal data
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  getKmeansCluster(self, nclust, ninit, *dsl)
     |      gets cluster parameters
     |      
     |      Parameters
     |              nclust : num of clusters
     |              ninit: num of intializations
     |              dsl: list of data set name or list or numpy array
     |  
     |  getLessThanValues(self, ds, cvalue)
     |      gets values less than given value
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              cvalue: condition value
     |  
     |  getMaRmseNoisiness(self, ds, wsize=5)
     |      gets noisiness based on RMSE with moving average
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              wsize : window size
     |  
     |  getMaxRelMinRedFeatures(self, fdst, tdst, nfeatures, nbins=20)
     |      get top n features based on max relevance and min redudancy     algorithm
     |      
     |      Parameters
     |              fdst: list of pair of data set name or list or numpy array and data type
     |              tdst: target data set name or list or numpy array and data type (cat for classification num for regression)
     |              nfeatures : desired no of features
     |              nbins : no of bins for numerical data
     |  
     |  getMutInfoFeatures(self, fdst, tdst, nfeatures, algo, nbins=20)
     |      get top n features based on various mutual information  based algorithm
     |      ref: Conditional ikelihood maximisation : A unifying framework for information 
     |      theoretic feature selection, Gavin Brown
     |      
     |      Parameters
     |              fdst: list of pair of data set name or list or numpy array and data type
     |              tdst: target data set name or list or numpy array and data type (cat for classification num for regression)
     |              nfeatures : desired no of features
     |              algo: mi based feature selection algorithm
     |              nbins : no of bins for numerical data
     |  
     |  getMutualInfo(self, dst, nbins=20)
     |      get mutiual information between 2 data sets,any combination numerical and categorical
     |      
     |      Parameters
     |              dst : data source , data type, data source , data type
     |              nbins : num of bins
     |  
     |  getNotes(self, ds)
     |      get data
     |      
     |      Parameters
     |              ds : data set name or list or numpy array with data
     |  
     |  getNullCount(self, ds)
     |      get count of null fields
     |      
     |      Parameters
     |              ds : data set name or list or numpy array with data
     |  
     |  getNumCatMutualInfo(self, nds, cds, nbins=20)
     |      get mutiual information between numeric and categorical data
     |      
     |      Parameters
     |              nds: numeric data set name or list or numpy array
     |              cds: categoric data set name or list 
     |              nbins: num of bins
     |  
     |  getNumericData(self, ds)
     |      get numeric data
     |      
     |      Parameters
     |              ds : data set name or list or numpy array with data
     |  
     |  getOutliersWithCovarDeterminant(self, contamination, *dsl)
     |      gets outliers using covariance determinan
     |      
     |      Parameters
     |              contamination : proportion of outliers in the data set
     |              dsl: list of data set name or list or numpy array
     |  
     |  getOutliersWithIsoForest(self, contamination, *dsl)
     |      finds outliers using isolation forest
     |      
     |      Parameters
     |              contamination : proportion of outliers in the data set
     |              dsl: list of data set name or list or numpy array
     |  
     |  getOutliersWithLocalFactor(self, contamination, *dsl)
     |      gets outliers using local outlier factor
     |      
     |      Parameters
     |              contamination : proportion of outliers in the data set
     |              dsl: list of data set name or list or numpy array
     |  
     |  getOutliersWithSupVecMach(self, nu, *dsl)
     |      gets outliers using one class svm
     |      
     |      Parameters
     |              nu : upper bound on the fraction of training errors and a lower bound of the fraction of support vectors
     |              dsl: list of data set name or list or numpy array
     |  
     |  getOutliersWithZscore(self, ds, zthreshold, stats=None)
     |      gets outliers using zscore
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              zthreshold : z score threshold
     |              stats : tuple cintaining mean and std dev
     |  
     |  getParAutoCorr(self, ds, lags, alpha=0.05)
     |      gets partial auts correlation
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              lags: num of lags
     |              alpha: confidence level
     |  
     |  getPearsonCorr(self, ds1, ds2, sigLev=0.05)
     |      gets pearson correlation coefficient 
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |  
     |  getPercentile(self, ds, value)
     |      gets percentile
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              value: the value
     |  
     |  getPointBiserialCorr(self, ds1, ds2, sigLev=0.05)
     |      point biserial  correlation  between binary and numeric
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  getPrincComp(self, ncomp, *dsl)
     |      finds pricipal componenet parameters
     |      
     |      Parameters
     |              ncomp : num of pricipal componenets
     |              dsl: list of data set name or list or numpy array
     |  
     |  getRegFit(self, xvalues, yvalues, slope, intercept)
     |      gets fitted line and residue
     |      
     |      Parameters
     |              x : x values
     |              y : y values
     |              slope : regression slope
     |              intercept : regressiob intercept
     |  
     |  getRelEntropy(self, ds1, ds2, nbins=20)
     |      get relative entropy or KL divergence
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              nbins: num of bins
     |  
     |  getSpearmanRankCorr(self, ds1, ds2, sigLev=0.05)
     |      gets spearman correlation coefficient
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  getStats(self, ds, nextreme=5)
     |      gets summary statistics
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              nextreme: num of extreme values
     |  
     |  getStatsCat(self, ds)
     |      gets summary statistics for categorical data
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  getSubsequenceOutliersWithDissimilarity(self, subSeqSize, ds)
     |      gets subsequence outlier with subsequence pairwise disimilarity
     |      
     |      Parameters
     |              subSeqSize : sub sequence size
     |              ds: data set name or list or numpy array
     |  
     |  getTimeSeriesComponents(self, ds, model, freq, summaryOnly, doPlot=False)
     |      extracts trend, cycle and residue components of time series
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              model : model type
     |              freq : seasnality period
     |              summaryOnly : True if only summary needed in output
     |              doPlot: true if plotting needed
     |  
     |  getTrend(self, ds, doPlot=False)
     |      get trend
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              doPlot: true if plotting needed
     |  
     |  getTwoCatMutualInfo(self, cds1, cds2)
     |      get mutiual information between 2 categorical data sets
     |      
     |      Parameters
     |              cds1 : categoric data set name or list 
     |              cds2 : categoric data set name or list
     |  
     |  getUniqueValueCounts(self, ds, maxCnt=10)
     |      gets unique values and counts
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              maxCnt; max value count pairs to return
     |  
     |  getValueAtPercentile(self, ds, percent)
     |      gets value at percentile
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              percent: percentile
     |  
     |  getValueRangePercentile(self, ds, value1, value2)
     |      gets percentile
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              value1: first value
     |              value2: second value
     |  
     |  isMonotonicallyChanging(self, ds)
     |      checks if monotonically increasing or decreasing
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  loadCatFloatDataFrame(self, ds1, ds2)
     |      loads float and cat data into data frame
     |      
     |      Parameters
     |              ds1: data set name or list
     |              ds2: data set name or list or numpy array
     |  
     |  oneSpaceEntropy(self, ds, scaMethod='zscale')
     |      gets one space  entroty  (ref:  Estimating mutual information by Kraskov)
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  plot(self, ds, yscale=None)
     |      plots data
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              yscale: y scale
     |  
     |  plotAutoCorr(self, ds, lags, alpha, diffOrder=0)
     |      plots auto correlation
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              lags: num of lags
     |              alpha: confidence level
     |  
     |  plotCrossCorr(self, ds1, ds2, normed, lags)
     |      plots cross correlation 
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              normed: If True, input vectors are normalised to unit 
     |              lags: num of lags
     |  
     |  plotHist(self, ds, cumulative, density, nbins=20)
     |      plots histogram
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              cumulative : True if cumulative
     |              density : True to normalize for probability density
     |              nbins : no of bins
     |  
     |  plotParAcf(self, ds, lags, alpha)
     |      partial auto correlation
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              lags: num of lags
     |              alpha: confidence level
     |  
     |  plotRegFit(self, x, y, slope, intercept)
     |      plot linear rgeression fit line
     |      
     |      Parameters
     |              x : x values
     |              y : y values
     |              slope : slope
     |              intercept : intercept
     |  
     |  plotZoomed(self, ds, beg, end, yscale=None)
     |      plots zoomed data
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              beg: begin offset
     |              end: end offset
     |              yscale: y scale
     |  
     |  print(self, ds)
     |      prunt data
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |  
     |  queryDataFrameData(self, df, *columns)
     |      query column data type  from a data frame
     |      
     |      Parameters
     |              df : data frame with data
     |              columns : indexes followed by column name or column names
     |  
     |  queryFileData(self, filePath, *columns)
     |      query column data type  from a data file
     |      
     |      Parameters
     |              filePath : path of file with data
     |              columns : indexes followed by column names or column names
     |  
     |  remData(self, ds)
     |      removes data set
     |      
     |      Parameters
     |              ds : data set name
     |  
     |  restore(self, filePath)
     |      restore checkpoint
     |      
     |      Parameters
     |              filePath : path of file from where to store
     |  
     |  save(self, filePath)
     |      save checkpoint
     |      
     |      Parameters
     |              filePath : path of file where saved
     |  
     |  scatterPlot(self, ds1, ds2)
     |      scatter plots data
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |  
     |  setVerbose(self, verbose)
     |      sets verbose
     |      
     |      Parameters
     |              verbose : True for verbosity
     |  
     |  showNames(self)
     |      lists data set names
     |  
     |  testDistrAnderson(self, ds, dist, sigLev=0.05)
     |      Anderson test for normal, expon, logistic, gumbel, gumbel_l, gumbel_r
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              dist: type of distribution
     |              sigLev: statistical significance level
     |  
     |  testNormalDagast(self, ds, sigLev=0.05)
     |      D’Agostino’s K square  normalcy test
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testNormalJarqBera(self, ds, sigLev=0.05)
     |      jarque bera normalcy test
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testNormalShapWilk(self, ds, sigLev=0.05)
     |      shapiro wilks normalcy test
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testSkew(self, ds, sigLev=0.05)
     |      test skew wrt  normal distr
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testStationaryAdf(self, ds, regression, autolag, sigLev=0.05)
     |      Adf stationary test null hyp not stationary
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              regression: constant and trend order to include in regression
     |              autolag: method to use when automatically determining the lag
     |              sigLev: statistical significance level
     |  
     |  testStationaryKpss(self, ds, regression, nlags, sigLev=0.05)
     |      Kpss stationary test null hyp  stationary
     |      
     |      Parameters
     |              ds: data set name or list or numpy array
     |              regression: constant and trend order to include in regression
     |              nlags : no of lags
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleAnderson(self, ds1, ds2, sigLev=0.05)
     |      Anderson 2 sample statistic     
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleCvm(self, ds1, ds2, sigLev=0.05)
     |      2 sample cramer von mises
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleEs(self, ds1, ds2, sigLev=0.05)
     |      Epps Singleton 2 sample statistic       
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleFriedman(self, ds1, ds2, ds3, sigLev=0.05)
     |      Friedman 2 sample statistic     
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleKs(self, ds1, ds2, sigLev=0.05)
     |      Kolmogorov Sminov 2 sample statistic    
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleKw(self, ds1, ds2, sigLev=0.05)
     |      Kruskal-Wallis 2 sample statistic       
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleMedMood(self, ds1, ds2, sigLev=0.05)
     |      Mood 2 sample median statistic  
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleMw(self, ds1, ds2, sigLev=0.05)
     |      Mann-Whitney  2 sample statistic
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleScaleAb(self, ds1, ds2, sigLev=0.05)
     |      Ansari Bradley 2 sample scale statistic 
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleScaleMood(self, ds1, ds2, sigLev=0.05)
     |      Mood 2 sample scale statistic   
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleStudent(self, ds1, ds2, sigLev=0.05)
     |      student t 2 sample test
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleVarBartlet(self, ds1, ds2, sigLev=0.05)
     |      Ansari Bradley 2 sample scale statistic 
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleVarFk(self, ds1, ds2, sigLev=0.05)
     |      Fligner-Killeen 2 sample variance statistic     
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleVarLevene(self, ds1, ds2, sigLev=0.05)
     |      Levene 2 sample variance statistic      
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleWasserstein(self, ds1, ds2)
     |      Wasserstein 2 sample statistic  
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |  
     |  testTwoSampleWilcox(self, ds1, ds2, sigLev=0.05)
     |      Wilcoxon Signed-Rank 2 sample statistic
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleZa(self, ds1, ds2, sigLev=0.05)
     |      Zhang-A 2 sample statistic      
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleZc(self, ds1, ds2, sigLev=0.05)
     |      Zhang-C 2 sample statistic      
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  testTwoSampleZk(self, ds1, ds2, sigLev=0.05)
     |      Zhang-K 2 sample statistic      
     |      
     |      Parameters
     |              ds1: data set name or list or numpy array
     |              ds2: data set name or list or numpy array
     |              sigLev: statistical significance level
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
    
    class DataSetMetaData(builtins.object)
     |  DataSetMetaData(dtype)
     |  
     |  data set meta data
     |  
     |  Methods defined here:
     |  
     |  __init__(self, dtype)
     |      Initialize self.  See help(type(self)) for accurate signature.
     |  
     |  addNote(self, note)
     |      add note
     |  
     |  ----------------------------------------------------------------------
     |  Data descriptors defined here:
     |  
     |  __dict__
     |      dictionary for instance variables (if defined)
     |  
     |  __weakref__
     |      list of weak references to the object (if defined)
     |  
     |  ----------------------------------------------------------------------
     |  Data and other attributes defined here:
     |  
     |  dtypeBin = 3
     |  
     |  dtypeCat = 2
     |  
     |  dtypeNum = 1


## Documentation for mcsim module

NAME
    matumizi.mcsim

CLASSES
    builtins.object
        MonteCarloSimulator
    
    class MonteCarloSimulator(builtins.object)
     |  MonteCarloSimulator(numIter, callback, logFilePath, logLevName)
     |  
     |  monte carlo simulator for intergation, various statistic for complex fumctions
     |  
     |  Methods defined here:
     |  
     |  __init__(self, numIter, callback, logFilePath, logLevName)
     |      constructor
     |      
     |      Parameters
     |              numIter :num of iterations
     |              callback : call back method
     |              logFilePath : log file path
     |              logLevName : log level
     |  
     |  cumDistr(self, tailStart, tailEnd, numIntPoints)
     |      cumulative distribution at tail
     |      
     |      Parameters
     |              tailStart : tail start
     |              tailEnd : tail end
     |              numIntPoints : no of interpolation points
     |  
     |  drawHist(self, myTitle, myXlabel, myYlabel)
     |      draw histogram
     |      
     |      Parameters
     |              myTitle : title
     |              myXlabel : label for x
     |              myYlabel : label for y
     |  
     |  getCritValue(self, pvalue)
     |      critical value for probabaility threshold
     |      
     |      Parameters
     |              pvalue : pvalue
     |  
     |  getIntegral(self, bounds)
     |      integral
     |      
     |      Parameters
     |              bounds :  bound on sum
     |  
     |  getLowerTailStat(self, zvalue, numIntPoints=50)
     |      get lower tail stat
     |      
     |      Parameters
     |              zvalue : zscore upper bound 
     |              numIntPoints : no of interpolation point for cum distribution
     |  
     |  getMax(self)
     |      get max
     |  
     |  getMean(self)
     |      get average
     |  
     |  getMedian(self)
     |      get average
     |  
     |  getMin(self)
     |      get min
     |  
     |  getOutput(self)
     |      get raw output
     |  
     |  getPercentile(self, cvalue)
     |      percentile
     |      
     |      Parameters
     |              cvalue : value for percentile
     |  
     |  getStdDev(self)
     |      get std dev
     |  
     |  getSum(self)
     |      get sum
     |  
     |  getUpperTailStat(self, zvalue, numIntPoints=50)
     |      upper tail stat
     |      
     |      Parameters
     |              zvalue : zscore upper bound 
     |              numIntPoints : no of interpolation point for cum distribution
     |  
     |  interpolateCritValues(self, reqConf, cvaCounts, lowertTail, tailStart, tailEnd)
     |      interpolate for spefici confidence limits
     |      
     |      Parameters
     |              reqConf : confidence level values
     |              cvaCounts : cum values
     |              lowertTail : True if lower tail
     |              tailStart ; tail start
     |              tailEnd : tail end
     |  
     |  registerBernoulliTrialSampler(self, pr)
     |      bernoulli trial sampler
     |      
     |      Parameters
     |              pr : probability
     |  
     |  registerCustomSampler(self, sampler)
     |      permutation sampler with values
     |      
     |      Parameters
     |              sampler : sampler with sample() method
     |  
     |  registerDiscreteRejectSampler(self, xmin, xmax, step, *values)
     |      disccrete int sampler
     |      
     |      Parameters
     |              xmin : min  value
     |              xmax : max  value
     |              step : discrete step
     |              values : distr values
     |  
     |  registerExtraArgs(self, *args)
     |      extra args
     |      
     |      Parameters
     |              args : extra argument list
     |  
     |  registerGammaSampler(self, shape, scale)
     |      gamma sampler using numpy
     |      
     |      Parameters
     |              shape : shape
     |              scale : scale
     |  
     |  registerGaussianSampler(self, mean, sd)
     |      gaussian sampler
     |      
     |      Parameters
     |              mean : mean
     |              sd : std deviation
     |  
     |  registerJointNonParamRejectSampler(self, xmin, xbinWidth, xnbin, ymin, ybinWidth, ynbin, *values)
     |      joint nonparametric sampler
     |      
     |      Parameters
     |              xmin : min  value for x
     |              xbinWidth : bin width for x
     |              xnbin : no of bins for x
     |              ymin : min  value for y
     |              ybinWidth : bin width for y
     |              ynbin : no of bins for y
     |              values : distr values
     |  
     |  registerLogNormalSampler(self, mean, sd)
     |      log normal sampler using numpy
     |      
     |      Parameters
     |              mean : mean
     |              sd : std deviation
     |  
     |  registerMultiVarNormalSampler(self, numVar, *values)
     |      multi var gaussian sampler using numpy
     |      
     |      Parameters
     |              numVar : no of variables
     |              values : numVar mean values followed by numVar x numVar values for covar matrix
     |  
     |  registerNonParametricSampler(self, minv, binWidth, *values)
     |      nonparametric sampler
     |      
     |      Parameters
     |              xmin : min  value
     |              binWidth : bin width
     |              values : distr values
     |  
     |  registerNormalSampler(self, mean, sd)
     |      gaussian sampler using numpy
     |      
     |      Parameters
     |              mean : mean
     |              sd : std deviation
     |  
     |  registerNormalSamplerWithTrendCycle(self, mean, stdDev, trend, cycle, step=1)
     |      normal sampler with trend and cycle
     |      
     |      Parameters
     |              mean : mean
     |              stdDev : std deviation
     |              dmean : trend delta
     |              cycle : cycle values wrt base mean
     |              step : adjustment step for cycle and trend
     |  
     |  registerParetoSampler(self, mode, shape)
     |      pareto sampler using numpy
     |      
     |      Parameters
     |              mode : mode
     |              shape : shape
     |  
     |  registerPoissonSampler(self, rateOccur, maxSamp)
     |      poisson sampler
     |      
     |      Parameters
     |              rateOccur : rate of occurence
     |              maxSamp : max limit on no of samples
     |  
     |  registerRangePermutationSampler(self, minv, maxv, *numShuffles)
     |      permutation sampler with range
     |      
     |      Parameters
     |              minv : min of range
     |              maxv : max of range
     |              numShuffles : no of shuffles or range of no of shuffles
     |  
     |  registerTriangularSampler(self, min, max, vertexValue, vertexPos=None)
     |      triangular sampler
     |      
     |      Parameters
     |              xmin : min  value
     |              xmax : max  value
     |              vertexValue : distr value at vertex
     |              vertexPos : vertex pposition
     |  
     |  registerUniformSampler(self, minv, maxv)
     |      uniform sampler
     |      
     |      Parameters
     |              minv : min value
     |              maxv : max value
     |  
     |  registerValuesPermutationSampler(self, values, *numShuffles)
     |      permutation sampler with values
     |      
     |      Parameters
     |              values : list data
     |              numShuffles : no of shuffles or range of no of shuffles
     |  
     |  replSampler(self, iter)
     |      replace samper for this iteration
     |      
     |      Parameters
     |              iter : iteration number
     |  
     |  run(self)
     |      run simulator
     |  
     |  setOutput(self, values)
     |      set raw output
     |      
     |      Parameters
     |              values : output values
     |  
     |  setSampler(self, var, iter, sampler)
     |      set sampler for some variable when iteration reaches certain point
     |      
     |      Parameters
     |              var : sampler index
     |              iter : iteration count
     |              sampler : new sampler
     |  
     |  ----------------------------------------------------------------------






