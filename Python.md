## WOD

```python
with open(r'C:\path\file.txt', 'r') as myfile:
	modstext=[]
	newlist = [line.rstrip() for line in myfile.readlines()]
	counter = 0
	for x in newlist:
		crname = newlist[0+counter]
		genre = newlist[1+counter]
		coname = newlist[2+counter]
		date = newlist[3+counter]
		textent = newlist[4+counter]
			
		title=crname + ' reading ' + genre + ' at the ' + coname
		fulldate=datetime.strptime(date, '%m/%d/%y').strftime('%B %d, %Y')
		extent=textent.split(' ')[3]
		fname=crname.split(' ')[0]
		lname=crname.split(' ')[1]
		crnamer=lname + ', ' + fname
		
		modstext.append('<mods:mods xmlns:mods="http://www.loc.gov/mods/v3" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://www.loc.gov/mods/v3 http://www.loc.gov/standards/mods/v3/mods-3-4.xsd">' + '\n' + '<mods:titleInfo>' + '\n' + '<mods:title>' + title + '</mods:title>' + '\n' + '</mods:titleInfo>' + '\n' + '<mods:abstract>' + title + ', ' + fulldate +'.</mods:abstract>' + '\n' + '<mods:name>' + '<mods:namePart>' + crnamer + '</mods:namePart>' + '\n' + '<mods:role>' + '\n' + '<mods:roleTerm authority="marcrelator" authorityURI="http://id.loc.gov/vocabulary/relators" valueURI="http://id.loc.gov/vocabulary/relators/cre">Creator</mods:roleTerm>' + '\n' + '</modsrole>' + '\n' + '</mods:name>' + '\n' + '<mods:name>' + '\n' + '<mods:namePart>' + coname + '</mods:namePart>' + '\n' + '<mods:role>' + '\n' + '<mods:roleTerm authority="marcrelator" authorityURI="http://id.loc.gov/vocabulary/relators" valueURI="http://id.loc.gov/vocabulary/relators/ctb">Contributor</mods:roleTerm>' + '\n' + '</mods:role>' + '\n' + '</mods:name>' + '\n' + '</mods:originInfo>' + '\n' + '<mods:dateCreated>' + date + '</mods:dateCreated>' + '\n' + '</mods:originInfo>' + '\n' + '<mods:language>' + '\n' + '<mods:languageTerm type="code" authority="iso639-2b">eng</mods:languageTerm>' + '\n' + '</mods:language>' + '\n' + '<mods:physicalDescription>' + '\n' + '<mods:extent>1 mp3 (' + extent + ')</mods:extent>' + '\n' + '<mods:digitalOrigin>born digital</mods:digitalOrigin>' + '\n' + '</mods:physicalDescription>' + '\n' + '<mods:typeOfResource>sound recording</mods:typeOfResource>' + '\n' + '<mods:genre>' + genre + '</mods:genre>' + '\n' + '</mods:mods>' + '\n \n')
		counter += 6
		with open(r'C:\path\file.txt', 'w') as txt:
			txt.writelines(modstext)
```