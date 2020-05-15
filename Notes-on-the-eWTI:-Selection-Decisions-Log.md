Using the data in the electronic [World Treaty Index (eWTI)](http://worldtreatyindex.com/) has required some careful vetting of the material. Below are my notes, in the form of a working log, on choices taken in selecting particular treaties for inclusion or exclusion, and discussion of the principles on which these selections were made.
[Note: earlier notes on these choices, 2017-2018, are in Google doc: WTI Quality Assurance. Move that here?]
...

### 1. Create a new WTI (29 April version), "7CULT+", 
This selection is basically just eWTI’s topic: 7CULT. But with some corrections and additions. The principle is to include all bilateral agreements that the WTI, and UNESCO, called "cultural": that means both (a) general cultural agreements and (b) narrow agreements on specific exchanges or programs labeled as cultural. So I create a new set called 7CULT+, by marking with the relevant agreements with "yes" in excel file column B "is_cultural?". 

7CULT+ includes: Everything that WTI places under 7CULT
  __PLUS__ 
+ A few 7EDUC agreements (especially from before 1950) that actually were general “intellectual” agreements.
+ All agreements related to film (which I had removed “yes“ from earlier)
  __MINUS__
- Agreements limited to specific dates (which were usually programs for exchanges, rather than general agreements), except where these were the first or only cultural agreement between the two states in question.

The reason to remove these time-specific agreements is that they are included in the WTI in a highly inconsistent manner, creating misleading results. For example, I removed the “yes” from 419561, “DDR-USSR Cultural Cooperation 1960.” This is just a _Notiz_ noting the “Protokoll zwischen der DDR und die USSR über die kulturelle Zusammenarbeit im Jahre 1960.” This was surely just the annual plan of activities based on the existing and still valid cultural accord of 1956 (which was filed with UNTS). Including this in our “yes” group would make sense, but it is inconsistent; I see from printed East German records that there was a similar agreement “für das Jahr 1959” signed on 26.2.1959, and that’s not in WTI at all. Similarly, a few countries, notably China (PRC), North Korea, and Yugoslavia, filed all of its single-year program amendments in their own national treaty publications, and these have been entered into WTI. Other countries had such year to year agreements, too, but they are not filed here. So counting the ones from these three states would distort the data set. Keeping the first or only ones of this kind between two states make sense, however: the logic of that choice is that this treaty establishes that there was contact, which is important for our network visualizations. 
		
### Create a new WTI (14 May version), including only General Cultural Agreements (7CULTGEN or 7GCA)
This will offer a count of only General Cultural Agreements, removing anything that looks narrow. I do this practically by saving a copy of WTI, and then removing YES from the CTs with dates in the title, any specific agreements (on film, books, exhibitions, and so on) and other narrow descriptors. 
	CHECK: re USA-USSR: remove several ”protocols” when creating 7CULTGEN.
