# Level 1
* Track ID
* Title
* Artist
* Album

# Basic (Include all of above)
* 'Rating Count'
* 'Track No'
* 'Duration'
* 'Added'
* 'Updated'

# Extended (Include all of above)
* 'Media ID'
* 'bitrate'
* 'audioChannels'
* 'audioCodec'
* 'container'


Level_2 = [
	('Rating Count' , '@ratingCount'),
	('Track No' , '@index'),
	('Year' , '@year'),
	('Duration' , '@duration'),
	('Added' , '@addedAt'),
	('Updated' , '@updatedAt')
	]

Level_3 = [
	('Media ID' , 'Media/@id'),
	('Bitrate' , 'Media/@bitrate'),
	('Audio Channels' , 'Media/@audioChannels'),
	('Audio Codec' , 'Media/@audioCodec'),
	('Container' , 'Media/@container'),
	('Media Title' , 'Media/@title')
	]

Level_4 = [
	('Part Duration' , 'Media/Part/@duration'),
	('Part File' , 'Media/Part/@file'),
	('Part Size' , 'Media/Part/@size'),
	('Part Container' , 'Media/Part/@container')
	]

Level_5 = [
	('Mood', 'Mood/@tag'),
	('Stream Selected' , 'Media/Part/Stream[@streamType=2]/@selected'),
	('Stream Codec' , 'Media/Part/Stream[@streamType=2]/@codec'),
	('Stream Index' , 'Media/Part/Stream[@streamType=2]/@index'),
	('Stream Channels' , 'Media/Part/Stream[@streamType=2]/@channels'),
	('Stream Bitrate' , 'Media/Part/Stream[@streamType=2]/@bitrate'),
	('Stream Audio Channel Layout' , 'Media/Part/Stream[@streamType=2]/@audioChannelLayout'),
	('Stream Bitrate Mode' , 'Media/Part/Stream[@streamType=2]/@bitrateMode'),
	('Stream Duration' , 'Media/Part/Stream[@streamType=2]/@duration'),
	('Stream Sampling Rate' , 'Media/Part/Stream[@streamType=2]/@samplingRate')