# Welcome to the Lingo wiki!

_**What Is Lingo?**_

Lingo (Linq-In-Go) Is Inspired By The Likes Of C# Linq And Java Streams, Trying To Provide A Unified Set Of Extensions To Help Developers Query Their Data Stored In Slices And Arrays Of Any Kind With Ease And Comfort.


So Far We Have Provided Following Extensions. Much More To Come Soon.


IMPORTANT : 'items' is a Slice Of any Struct

### Predicate
Accepts Slicecs Of Any Kind And Returns All The Items Which Their Name Field Equals To John

result := Predicate(items, "Name", "John")


### CopySlice

Returns A Pointer To A Newly Copied Slice. With No Other Reference Attached

dest = CopyToSlice(items)


### Chained Syntax

result,err := First(From(items).Where("Name", "John").Where("Flag", true))

result2,err2 := All(From(items).Where("Name", "John").Where("Flag", true))

result3,err3 := AllOrDefault(From(items).Where("Flag", true))

result4,err4 := FirstOrDefault(From(items).Where("Name", "John").Where("Flag", 2))

result5,err5 := All(From(items).Filter(func(search ComplexObjectToSearch) bool {
		return search.Name == "Jane" && search.Flag == true
}))



### Result Of Chained Syntax
In Chained Operations such As This One Below


result4,err4 := FirstOrDefault(From(items).Where("Naaaameeeeeeeee", "Mohammadreza Malikhan").Where("FlagGGGGggg", 2))

There Will Be 3 Errors Returned.

 1 - Invalid Property "Naaaameeeeeeeee"

 2 - Invalid Property "FlagGGGGggg" 

 3 - No Data Returned While Executing FirstOrDefault.