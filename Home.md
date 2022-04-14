# Documentation for matumizi package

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

DATA
    alphaTokens = ['A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', ...
    ftPerMile = 5280
    ftPerYard = 3
    loCaseChars = ['a', 'b', 'c', 'd', 'e', 'f', 'g', 'h', 'i', 'j', 'k', ...
    minInDay = 1440
    minInHour = 60
    numTokens = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9']
    secInDay = 86400
    secInHour = 3600
    secInMinute = 60
    secInMonth = 2628000.0
    secInWeek = 604800
    secInYear = 31536000
    tokens = ['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', 'A', 'B', ...
    typeFloat = 'float'
    typeInt = 'int'
    typeString = 'string'

FILE
    /usr/local/lib/python3.8/site-packages/matumizi/util.py







