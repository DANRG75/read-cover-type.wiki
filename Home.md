# READ COVER TYPE!

A simple spelling program for the BBC Microcomputer Model B based on the National Curriculum for England Key Stage 2 (Years 4-6) Word Lists that cover words that do not follow the standard patterns of written English.

The programme follows the familiar Read, Cover, Write methodology, and is an un-timed test (often the challenge of finding the right letter on the keyboard is harder than the actual spelling of the word) of ten words.


## FILES:

* README - a readme file

* spelling-test - the BBC Basic source code

* spell.dsd - A BBC disk image containing the Basic programme and a !BOOT file


spell.dsd should boot normally with shift-break else once the disk is loaded into the BBC, type:

CH."TEST"


WHAT IT DOES
------------

READ, COVER, TYPE! Introduces words from the National Curriculum Key Stage 2 Upper and Lower spelling lists, which the user can choose by pressing <1> or <2> to begin.

A word is then randomly chosen by the computer from the appropriate word list, and displayed on the screen for the user to READ. The user can be encouraged to READ the word aloud, or vocally sound out the letters if it helps, or just read the word in their head. This will largely depend on the confidence and ability of the user.  Once ready the user then presses the <space> key to hide, or COVER, the word. 

The user is then prompted to TYPE the word, and press <return>. The computer checks the spelling against the database of words, if the spelling is correct, a "well done" message is displayed, if an incorrect spelling is entered a message showing the correct spelling is shown. The user can then press <space> to go to the next word.

After 8 words have been shown and typed, the user is given a list of words that include any incorrect spellings along with some 'new' words randomly selected from the appropriate word-list. The user is asked to write these down as writing practice, and can be used as a basis for traditional pen and paper Read, Cover, Write exercises.

LEARNING OUTCOMES
-----------------

Spelling words, typing and writing!

THEORY
------

The programme is written around establishing a GROWTH MINDSET. When errors are made the progam gives positive reinforcement of the correct answer, and when correct input gives encourages the user to expand their knowledge. 

The word-list to copy down is presented as "try practicing these" rather than "these are what you got wrong". When the user gets a spelling correct the word-list to copy down adds words that were not in the test to encourage further growth. The word-lists are not presented to the user as a closed set of data which must be learned, and when learned the task is finished. Instead learning is established as an ever-evolving and never-ending process that involves repetition, and mastery is established as "I know this", rather than "You have finished this".

The programme encourages OVERLEARNING. This is a technique of continuing to repeat previously mastered skills to make sure they stick - a Premier League Footballer doesn't just kick a ball once and go home! The random selection of words given in the READ and TYPE section mixes words that may have already been mastered alongside new and unfamiliar words. The Year 5 and 6 option also includes the full set of Year 1 and 2 words, to reinforce previous learning. 

READ COVER TYPE is MULTIMODAL, and designed to work across multiple learning preferences and encourage learning through: 
	VISUAL  - using different colours to focus and shift attention to words
			- clean and consistent design language that emphasises rather than 	
			  distracts from the learning
			- users should be encouraged to use different colours for each word 	
			  when writing down words in their exercise book. 
	AUDIO 	- reading the words aloud 
			- sounding out letters
			- sounding out syllables
			- verbal assistance from instructor
	KINASTHETIC - typing finding and locating letters
				- handwriting engages muscle memory
	READ/WRITE - this should be largely self evident!
			- writing down world-list in exercise book
			- encourage users to find words in dictionary


As the user becomes familliar with the word-list trhough READ, COVER, TYPE! their own sets of known and not-yet-known will emerge. Focus can be placed on the not-yet learned words as part of the physical media.


TO-DO
-----

- rename file / project from TEST to something more friendly
- use different (random) "well done!" phrases.
- use score out of eight to determine end phrasing?
- PDF exercise book / instructors guide


LINKS & SOURCES
-------

Original National Curriculum Key Stage 2 word lists:
https://assets.publishing.service.gov.uk/government/uploads/system/uploads/attachment_data/file/335186/PRIMARY_national_curriculum_-_English_220714.pdf

Online BBC Emulator 
https://bbc.godbolt.org/?