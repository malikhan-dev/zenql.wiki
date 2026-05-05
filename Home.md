# Welcome to the Lingo wiki!

### Quick Tour

Lingo (Linq-In-Go) Is Inspired By The Likes Of C# Linq And Java Streams, Trying To Provide A Unified Set Of Extensions To Help Developers Query Their Data Stored In Slices And Arrays Of Any Kind With Ease And Comfort.


So Far We Have Provided Following Extensions. Much More To Come Soon.


IMPORTANT : 'items' is a Slice Of any Struct

**Predicate**
Accepts Slicecs Of Any Kind And Returns All The Items Which Their Name Field Equals To John

result := Predicate(items, "Name", "John")


**CopySlice**

Returns A Pointer To A Newly Copied Slice. With No Other Reference Attached

dest = CopyToSlice(items)


**Chained Syntax**

result,err := From(items).Where("Name", "John").Where("Flag", true).First()

result2,err2 := From(items).Where("Name", "John").Where("Flag", true).All()

result3,err3 := From(items).Where("Flag", true).AllOrDefault()

result4,err4 := From(items).Where("Name", "John").Where("Flag", 2).FirstOrDefault()

result5,err5 := From(items).Filter(func(search ComplexObjectToSearch) bool {
		return search.Name == "Jane" && search.Flag == true
}).All()



**Chained Operation Result**
In Chained Operations such As This One Below


result4,err4 := From(items).Where("Naaaameeeeeeeee", "Mohammadreza Malikhan").Where("FlagGGGGggg", 2).First()

There Will Be 3 Errors Returned.

 1 - Invalid Property "Naaaameeeeeeeee"

 2 - Invalid Property "FlagGGGGggg" 

 3 - No Data Returned While Executing FirstOrDefault.





[text](blob:https://web.bale.ai/449cffa7-104f-421f-96a0-c79bc0cbe971)