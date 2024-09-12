Code of the function:
```
/** Function that build a table representing array
 * Input is Array that require representation
 * currently function works with Single and doubledimensional arrays and single dimensional array with object as element of it.
 * Output is Text string starting with line break representing array values
 */
function PrintArrayAsTable(ArrayForPrint) {
  // Setting global variables for this function
  var IsDebugPrint = true;
  var DN = 0;
  var DebPrefix = "*** > PrintArrayAsTable_log > ";
  var DebText = "";
  var AddText = "";
  var LogCurrentTitle = "";
  var LogCurrentText = "";
  var LogFieldCharacter = "\n-";
  var LogFieldWidth = 30;
  var LogTabCharacter = "|";
  var LogShortColumnWidth = 9;
  var LogColumnWidth = 50;

  if (IsDebugPrint) DebText = DebPrefix + DNT(DN) + " Getting ArrayForPrint Type and Dimensions:"
  var ArrayasText = "";
  var ArrayTypeOf = typeof ArrayForPrint;
    ArrayasText += StringAppendVariable("ArrayTypeOf", ArrayTypeOf);
  var ArrayIsArray = Array.isArray(ArrayForPrint);
    ArrayasText += StringAppendVariable("ArrayIsArray", ArrayIsArray);
  try {
    var ArrayLength = ArrayForPrint.length;
  } catch (error) {
    var ArrayLength = 0;
    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Cannot get current element length.";
  }
  if (ArrayLength == "undefined") ArrayLength = 0;
    ArrayasText += StringAppendVariable("ArrayLength", ArrayLength);
  if (IsDebugPrint) {
    DebText += LogFieldCharacter + DNT(++DN) + " - Initial ArrayForPrint parameters:" + ArrayasText;
    debug.print(DebText);
  }
  
  if (IsDebugPrint) DebText = DebPrefix + DNT(++DN) + " Prepare a list of additional variable required for task:"
  var ToAddForPrint = []; // Array for printing additional objects
  var OutputNamesHeader = "";
  var OutputTypesHeader = "";
  var OutputValues = "";
  var TabLengthIndex = 0;
  var TabLengthValue = [];
  var ArrayHeaders = [];
  var ArrayHeaderTypes = [];
  var OutputValues = "";
  var DI = -1;
  if (IsDebugPrint) debug.print(DebText);

  if (IsDebugPrint) DebText = DebPrefix + DNT(++DN) + " Start building output for ArrayForPrint:"
  if (ArrayTypeOf == "object") {
    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint is " + ArrayTypeOf + " (if (ArrayTypeOf == object)).";
    if (ArrayIsArray) {
      if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint is an Array (if (ArrayIsArray)).:";
      if (ArrayLength > 0) {
        if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint has " + ArrayLength + " elements (if (ArrayLength > 0)):";
        if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " Process Array to Table based on datatypes in it. Browse through fields:";
        DI = -1;
        OutputNamesHeader = "";
        OutputTypesHeader = "";
        OutputValues = "";
        
        for (var i in ArrayForPrint) {
          DI = i;
          if (IsDebugPrint) {
            AddText = "." + DNT(DI) + " (" + ArrayLength + ")";
            DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Processing ArrayForPrint element " + i + ".";
          }
          var CurrentArrayElement = ArrayForPrint[i];
          var CurrentArrayTypeOf = typeof CurrentArrayElement;
          var CurrentArrayIsArray = Array.isArray(CurrentArrayElement);
          try {
            var CurrentArrayLength = CurrentArrayElement.length;
          } catch (error) {
            var CurrentArrayLength = 0;
            if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Cannot get current element length.";
          }
          if (CurrentArrayLength == "undefined") CurrentArrayLength = 0;

          if (DI == 0) {
            if (IsDebugPrint) {
              DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Creating Header. Reading a first element (It would help to identify a type of an array and how to output it):";
              DebText += LogFieldCharacter + " CurrentArrayTypeOf:" + CurrentArrayTypeOf;
              DebText += LogFieldCharacter + " CurrentArrayIsArray:" + CurrentArrayIsArray;
              DebText += LogFieldCharacter + " CurrentArrayLength:" + CurrentArrayLength;
            }
            if (CurrentArrayTypeOf == "object") {
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Provided ArrayForPrint first element is " + CurrentArrayTypeOf + " (if (CurrentArrayTypeOf == object)).";
              if (CurrentArrayIsArray) {
                if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Provided ArrayForPrint multidimentional Array.";
                if (CurrentArrayLength > 0) {
                  TabLengthIndex = LogShortColumnWidth;
                  for (var h = 0; h < CurrentArrayLength; h++) {
                    ArrayHeaders.push("Value " + DNT(h));
                    ArrayHeaderTypes.push(typeof CurrentArrayElement[h]);
                    var CurrentHeader = ArrayHeaders[h];
                    var CurrentHeaderLength = CurrentHeader.length;
                    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Analyze header [" + h + "." + CurrentHeader + "] is " + ArrayHeaderTypes[h] + " and " + CurrentHeaderLength + " characters. Calculating column length:";
                    TabLengthValue.push(LogShortColumnWidth);
                    if (TabLengthValue[h] < CurrentHeaderLength) TabLengthValue[h] = CurrentHeaderLength;
                    if (TabLengthValue[h] < ArrayHeaderTypes[h].length) TabLengthValue[h] = ArrayHeaderTypes[h].length;
                    for (var j in ArrayForPrint) {
                      if (String(j).length > TabLengthIndex) TabLengthIndex = String(j).length;
                      LogCurrentText = String(ArrayForPrint[j][h]);
                      if (LogCurrentText.length > TabLengthValue[h]) TabLengthValue[h] = LogCurrentText.length;
                    }
                    if (TabLengthValue[h] > LogColumnWidth) TabLengthValue[h] = LogColumnWidth;
                    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthValue[" + h + "]: " + TabLengthValue[h];
                  }
                  if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthIndex: " + TabLengthIndex;
                }
              } else {
                if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Provided ArrayForPrint is an Array of objects. Getting Titles:";
                ArrayHeaders = Object.keys(CurrentArrayElement);
                TabLengthIndex = LogShortColumnWidth;
                for (var h in ArrayHeaders) {
                  var CurrentHeader = ArrayHeaders[h];
                  var CurrentHeaderLength = CurrentHeader.length;
                  ArrayHeaderTypes.push(typeof CurrentArrayElement[ArrayHeaders[h]]);
                  if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Analyze header [" + h + "." + CurrentHeader + "] is " + ArrayHeaderTypes[h] + " and " + CurrentHeaderLength + " characters. Calculating column length:";
                  TabLengthValue.push(LogShortColumnWidth);
                  if (TabLengthValue[h] < CurrentHeaderLength) TabLengthValue[h] = CurrentHeaderLength;
                  if (TabLengthValue[h] < ArrayHeaderTypes[h].length) TabLengthValue[h] = ArrayHeaderTypes[h].length;
                  for (var j in ArrayForPrint) {
                    if (String(j).length > TabLengthIndex) TabLengthIndex = String(j).length;
                    LogCurrentText = String(ArrayForPrint[j][CurrentHeader]);
                    if (LogCurrentText.length > TabLengthValue[h]) TabLengthValue[h] = LogCurrentText.length;
                  }
                  if (TabLengthValue[h] > LogColumnWidth) TabLengthValue[h] = LogColumnWidth;
                  if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthValue[" + h + "]: " + TabLengthValue[h];
                }
                if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthIndex: " + TabLengthIndex;
              }
            } else {
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Provided ArrayForPrint first element is " + CurrentArrayTypeOf + " (if (CurrentArrayTypeOf == object)). Calculating column length";
              ArrayHeaders.push("Value");
              ArrayHeaderTypes.push(CurrentArrayTypeOf);
              TabLengthIndex = LogShortColumnWidth;
              var h = 0;
              var CurrentHeader = ArrayHeaders[h];
              var CurrentHeaderLength = CurrentHeader.length;
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Analyze header [" + h + "." + CurrentHeader + "] is " + ArrayHeaderTypes[h] + " and " + CurrentHeaderLength + " characters. Calculating column length:";
              TabLengthValue.push(LogShortColumnWidth);
              if (TabLengthValue[h] < CurrentHeaderLength) TabLengthValue[h] = CurrentHeaderLength;
              if (TabLengthValue[h] < ArrayHeaderTypes[h].length) TabLengthValue[h] = ArrayHeaderTypes[h].length;
              for (var j in ArrayForPrint) {
                if (String(j).length > TabLengthIndex) TabLengthIndex = String(j).length;
                LogCurrentText = String(ArrayForPrint[j]);
                if (LogCurrentText.length > TabLengthValue[h]) TabLengthValue[h] = LogCurrentText.length;
              }
              if (TabLengthValue[h] > LogColumnWidth) TabLengthValue[h] = LogColumnWidth;
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthValue[" + h + "]: " + TabLengthValue[h];
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - TabLengthIndex: " + TabLengthIndex;
            }
            if (ArrayHeaders.length > 0) {
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Building Titles:";
              OutputNamesHeader = StringTabularFormat("Index", LogTabCharacter, TabLengthIndex);
              OutputTypesHeader = StringTabularFormat("TypeOf", LogTabCharacter, TabLengthIndex);
              for (var h in ArrayHeaders) {
                OutputNamesHeader += StringTabularFormat(ArrayHeaders[h], LogTabCharacter, TabLengthValue[h]);
                OutputTypesHeader += StringTabularFormat(ArrayHeaderTypes[h], LogTabCharacter, TabLengthValue[h]);
              }
              OutputNamesHeader += LogTabCharacter;
              OutputTypesHeader += LogTabCharacter;
              if (CurrentArrayTypeOf == "object") {
                if (CurrentArrayIsArray) {
                  ArrayasText = "\n Multi Dimension Array with " + ArrayLength + " by " + ArrayHeaders.length + " elements is detected:";
                } else {
                  ArrayasText = "\n Array with " + ArrayLength + " elements containing objects with " + ArrayHeaders.length + " elements is detected:";
                }
              } else {
                ArrayasText = "\n Single Dimension Array with " + ArrayLength + " elements is detected:";
              }
              if (IsDebugPrint) {
                DebText += LogFieldCharacter + DNT(++DN) + AddText + " - OutputNamesHeader:\n" + OutputNamesHeader;
                DebText += LogFieldCharacter + DNT(++DN) + AddText + " - OutputTypesHeader:\n" + OutputTypesHeader;
                DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Header created." + ArrayasText;
                debug.print(DebText);
                DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint element " + i + ".";
              }
            } else {
              ArrayasText += "\nFail to create titles. Invalid array provided!!!";
              DebText += LogFieldCharacter + DNT(++DN) + " - Fail to create titles:" + ArrayasText;
              debug.print(DebText);
              DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint element " + i + ".";
            }
          }

          if (ArrayHeaders.length > 0) {
            if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " Filling in Data to output:";
            OutputValues += "\n" + StringTabularFormat(DNT(i), LogTabCharacter, TabLengthIndex);
            for (var h in ArrayHeaders) {
              if (CurrentArrayTypeOf == "object") {
                if (CurrentArrayIsArray) {
                  var CurrentArrayValue = CurrentArrayElement[h];
                } else {
                  var CurrentArrayValue = CurrentArrayElement[ArrayHeaders[h]];
                }
              } else {
                var CurrentArrayValue = CurrentArrayElement;
              }
              if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " Field [" + DNT(h)  + "." + ArrayHeaders[h] + "] (" + ArrayHeaderTypes[h] + ") value:" + String(CurrentArrayValue);
              OutputValues += StringTabularFormat(CurrentArrayValue, LogTabCharacter, TabLengthValue[h]);
              if (typeof CurrentArrayValue == "object") ToAddForPrint.push({
                      PrintDescription: "Array[" + i + "." + h + "." + ArrayHeaders[h] + "] is an object:"
                      ,PrintObject: CurrentArrayValue
                    });
            }
            OutputValues += LogTabCharacter;
            if (IsDebugPrint) {
              DebText += LogFieldCharacter + DNT(++DN) + AddText + " - OutputValues:\n" + OutputValues;
              debug.print(DebText);
              DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint element " + i + ".";
            }
          }
        }

        if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " Building output value:";
        ArrayasText += "\n" + OutputNamesHeader + "\n" + OutputTypesHeader + OutputValues;

        if (IsDebugPrint) {
          DebText += LogFieldCharacter + DNT(++DN) + " - Array is prepared:" + ArrayasText;
          debug.print(DebText);
          DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint.";
        }
      } else {
        if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint has no elements (if (ArrayLength > 0)).:";
        ArrayasText += "\nProvided array has no data!!!";
        if (IsDebugPrint) {
          DebText += LogFieldCharacter + DNT(++DN) + " - Current step results:" + ArrayasText;
          debug.print(DebText);
          DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint.";
        }
      }
    } else {
      if (IsDebugPrint) {
        DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint is not an Array (if (ArrayIsArray)). Redirecting to Print it as an object:";
        debug.print(DebText);
        DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint.";
      }
      ArrayasText += PrintObjectAsTable(ArrayForPrint);
    }
  } else {
    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - Provided ArrayForPrint is not object or an array (if (ArrayTypeOf == object)).";
    ArrayasText += StringAppendVariable("Provided Value", ArrayForPrint);
    ArrayasText += "\nInvalid array provided!!!";
    if (IsDebugPrint) {
      DebText += LogFieldCharacter + DNT(++DN) + " - Current step results:" + ArrayasText;
      debug.print(DebText);
      DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint.";
    }
  }
  if (IsDebugPrint) {
    DebText += LogFieldCharacter + DNT(++DN) + " - Completed first step of process ArrayasText:" + ArrayasText;
    debug.print(DebText);
    DebText = DebPrefix + DNT(++DN) + AddText + " - Processing ArrayForPrint.";
  }

  if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - See if there are additional Objects to detail:";
  var AdditionalObjects = 0;
  try {
    AdditionalObjects = ToAddForPrint.length;
  } catch (error) {
    AdditionalObjects = 0;
    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + AddText + " - Cannot get number of objects to process.";
    debug.print(DebText);
  }
  if (AdditionalObjects == "undefined") AdditionalObjects = 0;
  if (AdditionalObjects > 0) {
    if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - We have another object to list. Printing it out relatively:";
    for (var i in ToAddForPrint) {
      if (IsDebugPrint) DebText += LogFieldCharacter + DNT(++DN) + " - " + ToAddForPrint[i].PrintDescription;
      var CurrentArrayElement = ToAddForPrint[i].PrintObject;
      var CurrentArrayIsArray = Array.isArray(CurrentArrayElement);
      if (CurrentArrayIsArray) {
        ArrayasText += "\n Array " + ToAddForPrint[i].PrintDescription
        ArrayasText += PrintArrayAsTable(CurrentArrayElement);
      } else {
        ArrayasText += "\n Object " + ToAddForPrint[i].PrintDescription
        ArrayasText += PrintObjectAsTable(CurrentArrayElement);
      }
    }
  }

  if (IsDebugPrint) {
    DebText += LogFieldCharacter + DNT(++DN) + " - Return final text and complete:";
    debug.print(DebText);
  }
  return ArrayasText;
}
`