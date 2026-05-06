# Welcome to the Lingo wiki!

### Quick Tour

Lingo (Linq-In-Go) Is Inspired By The Likes Of C# Linq And Java Streams, Trying To Provide A Unified Set Of Extensions To Help Developers Query Their Data Stored In Slices And Arrays Of Any Kind With Ease And Comfort.

<img width="1273" height="359" alt="Lingo5" src="https://github.com/user-attachments/assets/6b230dc5-01f7-47ad-b358-a1949f75c6b3" />

<img width="1178" height="308" alt="Lingo6" src="https://github.com/user-attachments/assets/eed784b1-ecd0-4177-91a0-71108734ff15" />


<img width="1287" height="465" alt="Screenshot from 2026-05-06 21-03-58" src="https://github.com/user-attachments/assets/d6ebf9cb-6a20-4a91-bb2d-aa6e9f019e47" />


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



