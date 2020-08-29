Welcome to the AndroidConcurrency2020 wiki!

Concurrency - Two or more operations are happening at the same time
Network, Database - must not be in main thread

## Simple threads
`thread(start = true){`
	`doSomething()`
`}`

Cons - if conf change - lose ref to this thread

## Kotlin coroutines
`CoroutineScope(Dispatchers.IO).launch {`
	`doSomething()`
`}`
Pros - switch between threads without callbacks

## Other
**JobIntentService**: _shorter, finite tasks with not constraints_

**WorkManager**: _deferrable tasks that are longer, have constraints, or are repeated periodically_
 
**Background service**: _state management with focused UI_

**Foreground service**: _visual or auditory elements - play music_


### Handler, runnable and thread

* Handler
`val runnable = object : Runnable() {`

	`fun run (){`
		`doSomething()`
	`}`
`}`

`Handler().post(runnable)` or just `Handler().post { doSomething() }`

* Thread
`val thread = Thread(runnable)`
`thread.start()`

In Kotlin - `thread(start - true){ doSomething() }`

> Send message to ui form another thread

`val handler = Handler(Looper.getMainLoooper()){`
	`handleMessage(message){`
	`Val bundle = message.data.getString(KEY)`
`}`
`} `

Inside `thread { handler.sendMessage(Message().putString(KEY, VAL)) }`

# Long running tasks

IntentService - deprecated  api 11 - run in it’s own thread
Register in manifest
Context.startService(intent)
When it starts - goes to -> onHandleIntent()

JobIntentService (instead IntenttService which is deprecated in 8) - has it’s own background thread
JobScheduler - used for differed tasks in api 8, not available in earlier versions, tasks can be delayed by doze mode
JobIntentService - same as JobScheduler, but runs on earlier versions of android
It needs permissions BIND_JOB_SERVICE
Instead onHandleIntent -> changed onHandleWork(intent)
Require JOJB_ID - unique
To start -> enqueueWork()

How to update ui:
ResultReciever(handler){
Override fun onRecieveResult (){
}}
Pass it to jobIntentService as parcelable 

____________________

WorkManager - has constraints, - e/g/  run when Charging, has Wifi …
Override doWork()
To call : workRequest = OnetimeworkReqiestBuilder().build()
WorkManager.getInstance(appContext).enqueue(workRequest)

Constraints: Constraints.Builder()
setRequiredNetworkType(CONNECTED)
.build()

workReuest.setConstraint(constraints)

How to get UI updates:
workManager.getWorkInfoByIdLiveData(workRequest.id)
.observe(
it.state == State.Succeeded{
If.outputData.getString(KEY)
}
)

To pass data:
In worker
doWork(){
…
workDataOf(KEY to data)
}
Limit on workDataOf, better to save large result data

How to see updates progress loading:
CouroutineWorker

doWork {
	setProgress(KEY to “Doing some work”)
}

____________________________________
Manage long running tasks

Services
Make not exported - not to share with other apps
MyBinder : Binder {
Fun GetService{
Return this 
}
}

In service onBind(){
	return binder
}

In activity:
connection= ServiceConnection{

onServiceConnected(){
Binder = service.getService as MyBinder
}
}

onStart{

Intent(Service).apply{

	bindService()
}
}

onStop(){
unBindService()
}

Service can be both bound and started
Started service lifecycle is independent of its starter
Runs in same process and in the main thread

To start service:
startService()
To restart:
onStartCommand() {
Return START_STICKY
}
Now services have stricter behavior :
Android 7 -> limited implicit broadcasts and app standby
Android 8 -> limited location and wake lock management
Android 9 -> added App buckets for proitirizing resource requests - developers don’t have access

So, what should I use?

JobIntentService: shorter, finite tasks with no constraints
WorkManager: taks that are longer, have constraints , or are repeated periodically
Background service: state management with focused UI
Foreground service: visual elements - notification, for music player
________________
Foreground service

- Create Permission -> foreground_service

CreateNotificatio:
Fun createNotificatioonChannel(): String{

	NotificationChannel(id, name, IMPORTANCE_NONE).also{
It.lockscreenVisisbility = PUBLIC
Val notificationManager = getSyctemService(NOTIFICATION_SERVICCE) as NotificationManager
notificationManager.createNotificationChannel(it)
}
Return channelId
}

Private fun displayForegroundNotificatioon(){
	if (Version.SDK_INT >= Versiooon_Coode.O){
		createNotificationChannel()
}
Val notificationIntent = Intent(this, MainActivity::class.jave)
Val pendingIntent = PendingIntent.getActivity(this, 0, notificationIntent, 0)
Val notification = NotificationCompat.Buiilder(this, channelId)
	.setContentTitle(“Playing music”)
	.setSmallIcon(R.drawable…)
	.setContentIntent(pendingIntent)
	.setPriority(HIGH)
	.setWhen(0)
	.build()

starttForeground(id= 1001, notification)
}

When stop playing -> stopForeground()

_____________________
How to add action buttons to notification:

Val notification ….
	.addAction(0, “Play”, startIntent)

In onStartCommand(intent: ){
when(intent.action){
	KEY ->
}
}

