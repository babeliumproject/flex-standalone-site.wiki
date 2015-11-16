Babelium API (PHP) {.P31}
------------------

This section describes the PHP API for accessing Babelium services from
remote sites.

Classes and interfaces

Auth

Allows the user to authenticate on the Babelium system

Logs the user out and clears the session data

doLogout() : boolean

Generates a random communication token that will be used in the
following API calls.

getCommunicationToken(String \$secretKey) : boolean | string

Checks the provided authentication data and logs the user in the system
if everything is ok

processLogin([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$user) : mixed

Sends again the account activation email if the provided user is valid
and not active.

resendActivationEmail([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$user) : string

\
Credit

This service should be available only to valid and authenticated users.

Retrieves current user's credit activity since he registered in the
system

getAllTimeCreditHistory() : array

Retrieves current user's credit activity of the current day

getCurrentDayCreditHistory() : array

Retrieves current user's credit activity of the last month

getLastMonthCreditHistory() : array

Retrieves current user's credit activity of the last week

getLastWeekCreditHistory() : array

\
Evaluation

This class stores all the methods that have something to do with the
evaluation of the exercises and their responses

Adds new assessment data to the provided response

addAssessment([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$evalData) 

Adds new assessment data to the provided response (plus video-comment
data)

addVideoAssessment([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$evalData) 

Retrieves the details of the assessment(s) of a particular response

detailsOfAssessedResponse(int \$responseId) : array

Retrieves the assessment data of a particular response to build a chart

getEvaluationChartData(int \$responseId) : array

Retrieves the responses which the current user evaluated to another user

getResponsesAssessedByCurrentUser() : array

Retrieves those responses of the current user that have been evaluated
by another user

getResponsesAssessedToCurrentUser() : array

Retrieves all the responses that haven't been evaluated (and can be
evaluated) by the current user

getResponsesWaitingAssessment() : array

\
Exercise

Class to perform exercise related operations

Adds a new score to the provided exercise id

addExerciseScore([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$score) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

Reports about an exercise/video that breaks the rules of the site

addInappropriateExerciseReport([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$report) : int
                                                                                                                        
Saves information about a exercise that's being just uploaded and marks
it to be reencoded to meet Babelium's video specification via a cron
task.

addUnprocessedExercise([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$exercise) 

Saves information about a exercise that's being published using the
webcam.

addWebcamExercise([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$exercise) 

Filters an exercise list using a language setting of the currently
logged-in user

filterByLanguage(array \$searchList, String \$languagePurpose) : array

Returns the bayesian average score of an exercise id (the arithmetic
average score is not accurate information in statistical terms so a
weighted value is used instead)

getExerciseAvgBayesianScore(int \$exerciseId) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

Gets information about an exercise using its id

getExerciseById(\$id) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

Gets information about an exercise using its name (or filehash)

getExerciseByName(\$name) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

Returns the descriptors of the provided exercise (if any)

getExerciseDescriptors(int \$exerciseId) : mixed

Gets the available subtitle languages for the provided exercise id

getExerciseLocales(int \$exerciseId) : array

Gets a list of all the available exercises sorted by date

getExercises() : mixed

Gets a list of all the exercises that are available and whose subtitling
has not been marked as complete.

getExercisesUnfinishedSubtitling() : mixed

Gets a list of all the exercises that are available and ready to be
practiced (it has subtitles and those subtitles are marked as complete).

getRecordableExercises() : mixed
                                                                                  
Add the descriptors this exercise helps to achieve

insertDescriptors(array \$descriptorIds, int \$exerciseId) 

Inserts a list of tags in the database.

insertTags(array \$tags, \$exerciseId) 

Parses a list of language common framework descriptors using their id

parseDescriptors(array \$descriptors) : array

Parses the tags that were sent with the upload form

parseExerciseTags(String \$tags) : array

Check if the user has already rated this exercise today

userRatedExercise([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$score) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

Check if the user has already reported about this exercise

userReportedExercise([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$report) : [\\stdClass](http://php.net/manual/en/class.stdclass.php)

\
Home

Class to perform user's recent activity or homepage activy operations

Returns a list of the most recently uploaded videos that are available
to be subtitled or practiced

latestAvailableVideos() : mixed

Returns the messages of the day (in the specified language) that a
logged-in user can see

signedMessagesOfTheDay(String \$messageLocale) : mixed

Returns a list of the exercises with best scores and most views

topScoreMostViewedVideos() : mixed

Returns the messages of the day (in the specified language) that visitor
users can see

unsignedMessagesOfTheDay(String \$messageLocale) : mixed

Returns the latest 5 assessments the currently logged-in user has done
to other users

usersLatestGivenAssessments() : mixed

Returns the latest 5 assessments the currently logged-in user has
received

usersLatestReceivedAssessments() : mixed

Returns the latest videos uplodaded by the currently logged-in user

usersLatestUploadedVideos() : array

\
Preference

Class to retrieve application preference data

Retrieve the application preferences in a key=value fashion

getAppPreferences() : mixed

Retrieve the exercise descriptors in all the available languages

getExerciseDescriptors() 

\
Register

This class performs signup and user activation operations

Activates the user profile so that the user is able to use the system

activate([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$user) 

Sign-up a new user in the system

register([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$user) 

Response

This class performs exercise response related operations

Makes a response public which means it can be assessed by other users
with enough knowledge of the target language

makePublic([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$data) 

Saves a response attempt of the user so that other users can assess
his/her work

saveResponse([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$data) : int

\
Subtitle

This class performs subtitle related operations

Returns all the subtitles available to the provided exercise

getExerciseSubtitles(int \$exerciseId) : mixed

Returns an array of subtitle lines for the given exercise.

getSubtitleLines([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$subtitle) : mixed

Gets the lines of the provided subtitle identificator

getSubtitleLinesUsingId(int \$subtitleId) : mixed

Wrapper function for adding a new subtitle and subtitle lines to the
database.

saveSubtitles([\\stdClass](http://php.net/manual/en/class.stdclass.php) \$subtitleData) : mixed

 

User

This class performs user related operations

Substitute the old password of the user with the new one (both passwords
are provided as their SHA1 hashes).

changePass(\$oldpass, \$newpass) 

Delete the videos of the current user given as an array of string
video-identifiers.

deleteSelectedVideos(\$selectedVideos) 

Select the top ten ranked user names and credits, according to their
credit count balance.

getTopTenCredited() 

A keepAlive function called automatically by the client application in
order to keep the user session open.

keepAlive() 

 

Modifies the languages' knowledge level of current user. First, the
method deletes all of the information related to the languages mastered

by the users. Then, using the array of UserLanguageVO objects given as
argument, it sets all the languages and mastering levels provided.

modifyUserLanguages(\$languages) 

Update the real name, surname and email of the current user (data is
provided as a UserVO object).

modifyUserPersonalData(\$personalData) 

Update the user provided video exercise properties (title, description,
tags, license, reference and language) with the data given as argument
(ExerciseVO object).

modifyVideoData(\$videoData) 

Reset the password of the username or email provided (the user will
receive a confirmation mail).

restorePass(\$username) 

Get all the videos uploaded or recorded by current user.

retrieveUserVideos() 

\
UserVideoHistory

This class provides means to record statistical data about the user's
activity on the system

Save -for statistical purposes- the attempt of the user trying to record
an answer to an exercise (the exercise details will be given in the
UserVideoHistoryVO object argument)

exerciseAttemptResponse(\$videoHistoryData) 

Save -for statistical purposes- data about the completed attempt of the
user's answer to an exercise (the exercise details will be given in the
UserVideoHistoryVO object argument)

exerciseSaveResponse(\$videoHistoryData) 

Save -for statistical purposes- the attempt of the user trying to record
an answer to an exercise (the exercise details will be given in the
UserVideoHistoryVO object argument)

exerciseWatched(\$videoHistoryData) 

VideoProcessor

Helper class to perform media transcoding tasks.

Fixes the Flash Player 11.2.x bug that makes audio-only FLV files
non-playable by adding a 8x8px black image for the video stream.

addDummyVideo(String \$dummyImagePath, String \$inputPath,
String \$outputPath) : String

 

 

Extract an audio subsample from the input file provided as argument
(starting from the \$startTime second and up to the \$endTime second,
applying an optional volume boost between 0 and 2600) and save it as the
output file name given as second parameter.

audioSubsample(\$inputFilePath, \$outputFilePath, \$startTime,
\$endTime, \$volume) 

Checks if the provided file pertains to a certain mime type category

checkMimeType(String \$filePath, int \$type) : boolean

Concatenates the wav files of the provided path that begin with the
provided prefix and puts the concatenated wav file in the provided path.

concatAudio(String \$inputPath, String \$filePrefix,
String \$outputPath) 

Extract the audio channel (or channels, depending on the number of audio
channels given by the \$audioChannels parameter) from a video file
provided as first argument. The result will be saved in \$outputFilePath
an encoded with the audio sample rate provided as last argument.

demuxEncodeAudio(\$inputFilePath, \$outputFilePath, \$audioChannels,
\$audioSamplerate) 

Merges two input videos in one output video file with provided
dimensions (\$widthx\$height), muxing the provided input audio file.

mergeVideo(String \$inputVideoPath1, String \$inputVideoPath2,
String \$outputVideoPath, String \$inputAudioPath, int \$width,
int \$height) 

Add the audio channel provided in the \$inputAudioPath parameter to the
\$inputVideoPath video file and save the result in \$outputVideoPath.
The audio channel will be encoded in mp3 format, with 2 channels and a
44100 sample rate.

muxEncodeAudio(\$inputVideoPath, \$outputVideoPath, \$inputAudioPath) 

Determines if the given parameter is a media container and if so
retrieves information about it's different streams and duration.

retrieveMediaInfo(string \$filePath) 

Returns a provided character long random alphanumeric string

str\_makerand(int \$length, boolean \$useupper, boolean \$usenumbers) 

Takes various images from the provided video and creates a folder to
store them.

takeFolderedRandomSnapshots(string \$filePath, \$thumbPath,
\$posterPath, \$thumbnailWidth, \$thumbnailHeight, \$snapshotCount) 

Takes a thumbnail image of the provided video and leaves it at the
defined destination.

takeRandomSnapshot(string \$filePath, string \$outputImagePath,
\$snapshotWidth, \$snapshotHeight) 

Transcodes the provided video file into an FLV container video with
stereo MP3 audio.

transcodeToFlv(string \$inputFilepath, string \$outputFilepath,
int \$preset) 
                                                                                                                                                                  
