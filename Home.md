# Summary
A few years ago, a colleague of mine setup a pretty nice [AtmosFX](https://atmosfx.com/) display in his front window for Halloween.  The setup consisted of a digital projector projecting onto a screen placed in front of the window.  Once you have the system in place you are treated with the illusion of holograms or ghost floating in your window.  

My wife and son have always enjoyed decorating for Halloween and this year he was interested in setting up an AtmosFX system as part of our display.  So, with a few searches and couple of mouse clicks later our system arrived at the door.  We decided to set it up on a Saturday afternoon and in less than 20 minutes we were in business.  We were all set with an array of ghoulish apparitions and creepy scenes to scare and delight passersby.

# The concept
I’ve always been a fan of the Microsoft Kinect platform and have had the opportunity to create a few home projects that have allowed me to explore the sensor capabilities.  One of my favorite projects used a Kinect mounted on top of a servo powered base being driven by an Arduino processor.  For that project I decided to use the head joint of a BodyFrame to move the servo to keep the Kinect centered on the detected person.  It worked out quite well and when people entered the room the Kinect would appear to track them if they were in its field of vision.  So, armed with that capability along with the ability to manipulate a large display in the window I thought it would be unnerving to have an object follow you as you walked by the display.  All I needed was a way to project a hologram into the window and have it respond to the BodyFrame events fired from the Kinect.  

With this goal in mid I started conceptually piece together a solution that would allow me to create the display.  First, we’ll use the Microsoft Kinect to detect the people walking by and update the locations of the head joints.  Next, we can broadcast the events using SignalR this way I can use another application to react to the head tracking notifications.  I chose Unity to provide the visualization for two main reasons.  I had already had some experience with it developing a few personal projects for HoloLens.  Also, because it’s a perfect tool for managing and visualizing 3d applications.  So, with that in mind all I had to do was connect my App in Unity to my SignalR head tracking server broadcasting events from the Kinect and we would be all set.

# The Monitor
If I were building a production environment to consume and broadcast these events on a larger scale I would separate my Kinect detection ad SignalR management layers into different projects.  But since this is just for me to play around with for a weekend or so I decided to keep them in the same project, so don’t judge me.  Or if it makes you feel better go ahead and judge I don’t care.  Step one was to build my monitor class and have it fire off a delegate function when we found the head tracking joint in the BodyFrame stream.  Then, I decided to pass a HeadTrackingNotification as a parameter to the delegate function to allow anything subscribed to it to receive the notification when we detected a person.   

## HeadTrackingNotification.cs
        `namespace KinectMonitor.Services`
        `{`
            `public class HeadTrackingNotification`
            `{`
                `public ulong Person { get; set; }`
                `public float X { get; set; }`
                `public float Y { get; set; }`
                `public float Z { get; set; }`
            `}`
        `}`


# SignalR Server
I won’t cover every detail related to running SignalR in a Windows Form App.  If you want to go more in depth I’ll refer you to this post: [Using SignalR in WinForms and WPF](https://code.msdn.microsoft.com/Using-SignalR-in-WinForms-f1ec847b/view/SourceCode#content).  To notify clients that a head tracking event has a head tracking event has occurred I went with a simple SignalR hub. 

## BodyHub.cs
`using Microsoft.AspNet.SignalR;`
`using System.Threading.Tasks;`

`namespace KinectMonitor.Services`
`{`
    `public class BodyHub: Hub`
    `{`
        
        `public void SendHeadTracking(HeadTrackingNotification notification)`
        `{`
            `this.Clients.All.headTracked(notification);`
        `}`

        `public override Task OnConnected()`
        `{`
            `return base.OnConnected();`
        `}`

        `public override Task OnDisconnected(bool stopCalled)`
        `{`
            `return base.OnDisconnected(stopCalled);`
        `}`
    `}`
`}`

Everything is pulled together in the form using the Start / Stop button event handlers.
## Form1.cs
`using KinectMonitor.Services;`
`using Microsoft.AspNet.SignalR.Client;`
`using System;`
`using System.Windows.Forms;`

`namespace KinectMonitor`
`{`
    `public partial class Form1 : Form`
    `{`

        `private Monitor _monitor = null;`
        `private SignalRServer _server = null;`
        `private string _hostUri = "http://localhost:8080";`
        `private IHubProxy _hubProxy = null;`
        `private HubConnection _hubConnection = null;`
        `private string _clienName = Environment.MachineName + "_0";`

        `public Form1()`
        `{`
            `InitializeComponent();`
        `}`

        `public void StartMonitor()`
        `{`
            `if(this._monitor == null)`
            `{`
                `this._monitor = new Monitor();`
                
                `this._monitor.HeadTracked += _monitor_HeadTracked;`
            `}`

            `this._monitor.Start(0);`
        `}`

        

        `public void StopMonitor()`
        `{`
            `if (this._monitor != null)`
            `{`
                `this._monitor.Stop();`
            `}`
        `}`

        `public void StartServer()`
        `{`
            `if (this._server == null)`
            `{`
                `this._server = new SignalRServer(this._hostUri);`
            `}`

            `this._server.Start();`
        `}`

        `public void StopServer()`
        `{`
            `if(this._server != null)`
            `{`
                `this._server.Stop();`
                `this._server = null;`
            `}`
        `}`

        `private async void StartHubConnection()`
        `{`
            `if(this._hubConnection == null)`
            `{`
                `this._hubConnection = new HubConnection(this._hostUri);`
                `this._hubProxy = this._hubConnection.CreateHubProxy("BodyHub");`

                `// register the hub proxy`
                `this._hubProxy.On<string, string>("addMessage", (name, message) => {`
                    `this.Log(String.Format("Message received: {0}", message));`
                `});`

                `this._hubProxy.On<HeadTrackingNotification>("headTracked", (notification) => {`
                    `this.Log(String.Format("Head tracking received: {0}, {1}, {2}, {3}", notification.Person, notification.X, notification.Y, notification.Z));`
                `});`

                `try`
                `{`
                    `await this._hubConnection.Start();`
                    `this.Log("Connected to SignalR host");`
                `}`
                `catch (Exception ex)`
                `{`
                    `this.Log(String.Format( "Error attmpting to connect to SignalR host [{0}]. The message is: {1}", this._hostUri, ex.ToString()));`
                `}`
            `}`
        `}`

        `private void StopHubConnection()`
        `{`
            `if(this._hubConnection != null)`
            `{`
                `this._hubConnection.Stop();`
                `this._hubConnection.Dispose();`
                `this._hubConnection = null;`
            `}`
        `}`

        `public void Log(string message)`
        `{`
            `this.Log(message, DateTime.Now);`
        `}`

        `public void Log(string message, DateTime time)`
        `{`
            `String text = "";`
            `text = String.Format("\r\n{0} - {1}", time.ToString("yyyy.MM.dd HH:mm:ss.fff"), message);`

            `// ref: https://stackoverflow.com/questions/142003/cross-thread-operation-not-valid-control-accessed-from-a-thread-other-than-the`
            `if (this._debug.InvokeRequired)`
            `{`
                `this._debug.Invoke(new MethodInvoker(delegate { this._debug.AppendText(text); }));`
            `}`
            `else`
            `{`
                `this._debug.AppendText(text);`
            `}`
        `}`

        `private void _monitor_HeadTracked(object sender, HeadTrackingNotification e)`
        `{          `
            `// send the notifcation`
            `if(this._hubProxy != null)`
            `{`
                `this._hubProxy.Invoke("SendHeadTracking", e);`
            `}`
            `else`
            `{`
                `this.Log("No proxy found!");`
            `}`
        `}`
        
        `private void _run_Click(object sender, EventArgs e)`
        `{`
            `this._hubProxy.Invoke("SendHeadTracking", new HeadTrackingNotification() { Person = 1, X = 0.1f, Y = 0.2f, Z = 0.3f  });`
        `}`

        `private void _start_Click(object sender, EventArgs e)`
        `{`
            `this.StartServer();`
            `this.StartHubConnection();`
            `this.StartMonitor();`
        `}`

        `private void _stop_Click(object sender, EventArgs e)`
        `{`
            `this.StopMonitor();`
            `this.StopHubConnection();`
            `this.StopServer();`
        `}`

        `private void Form1_Load(object sender, EventArgs e)`
        `{`

        `}`
    `}`
`}`

# The Client
Now that we have the server up and running firing off events for head tracking items as they occur we need to create a client to consume those events and visualize them on the display.  So, after getting the head tracking service online I was ready to connect Unity client to the SignalR service.  I figured this would be a slam dunk since there are many well defined integration patterns that use the SignalR Nuget client libraries but wait I didn’t account for the fact that Unity uses Mono underneath so no NuGet for me.  Fortunately after a few searches I found the [SignalR client for .NET 2.0 by jenyayel](https://github.com/jenyayel/SignalR.Client.20).  

He has taken the time to compile the open source Signal R client using the .NET 2.0 libraries with NewtonSoft JSON as the underlying JSON library.  I compiled the projects supplied by jenyayel and added them to the Unity asset library and just like that I had a SignalR client inside Unity now all I had left was to do something with those head tracking notifications I’m going to get getting from my new Unity client.

To visualize the tracker, I decided to go with a free version of [Houdon’s Ecorche head](https://free3d.com/3d-model/houdons-ecorche-70135.html) I found over at Free3D.  It had the non-expressive look I was going for and the price was right.  After adding it to the scene I trimmed off the base and added two red point lights by the eyes.  The lights are going to be my visual hook to the scene with the idea being that when a passerby walks by the muted display the bright red lights will draw their attention to the screen.  Lastly, I setup a display camera approximately where I expected my subject to be in relation to the display.  

To finish it all up I created a script that instantiates an instance of the SignalR client and exposes several public properties that tie to the head and lights.  I also added a few that allow you to exaggerate the movement of the watcher on the X and Y axis.  This may help in selling the effect a bit more if the movement isn’t pronounced enough.  Another point to remember is that the Kinect can fire events for up to six bodies but in this case, I only wanted to track one.  I decided to accomplish this by only tracking the first person seen by the device and then locking on to another person only if I have not seen my tracking source for a specified interval.  Two seconds seemed to work out well for my scenario but just in case I wanted to change it I made it a configurable variable on the client.  Once the script was ready I attached to an empty object created on the scene and assigned the items in my scene to it.

##SignalRClient.cs
`using SignalR.Client._20.Hubs;`
`using System;`
`using System.Collections.Generic;`
`using UnityEngine;`
 
`// ref: https://github.com/jenyayel/SignalR.Client.20 `
`public class SignalRClient : MonoBehaviour {`
    `private int _floatDirection = 1;`
    `private HubConnection _hubConnection = null;`
    `private IHubProxy _proxy = null;`
    `private string _hubUri = "http://localhost:8080";`
    `private Dictionary<ulong, Tracker> _tracker = null;`
    `private ulong _lastTracked = 0;`
    `public float _movementMultiplier = 1;`
    `public float _xMultiplier = 1;`
    `public float _yMultiplier = 1;`
    `public float _zMultiplier = 1;`
    `public GameObject _watcher = null;`
    `public Camera _mainCamera = null;`
    `public Camera _displayCamera = null;`
    `public Light _leftEye = null;`
    `public Light _rightEye = null;`
    `public int _trackingTime = 2;`
    `public float _trackerXRotation = 0;`

    `// Use this for initialization`
    `void Start () {`


        `try`
        `{`
            `Log("Starting");`

            `this._hubConnection = new HubConnection(this._hubUri);`
            `this._proxy = this._hubConnection.CreateProxy("BodyHub");`

            `this._proxy.Subscribe("headTracked").Data += SignalRClient_Data;`

            `this._hubConnection.Start();`

            `this._mainCamera.enabled = false;`
            `this._displayCamera.enabled = true;`

            `Log("Started");`
        `}`
        `catch (Exception ex)`
        `{`
            `Log(ex.ToString());`
        `}`
	`}`

    `private void SignalRClient_Data(object[] obj)`
    `{`
        `try`
        `{`

            `HeadTrackingMsg msg = null;`
            `string json = String.Empty;`
            
            `json = obj[0].ToString();            `
            `msg = JsonUtility.FromJson<HeadTrackingMsg>(json);`

            `// store the tracking messages     `
            `if (this.HeadTracker.ContainsKey(msg.Person))`
            `{`
                `this.HeadTracker[msg.Person].person = msg;`
                `this.HeadTracker[msg.Person].time = DateTime.Now;`
            `}`
            `else`
            `{`
                `this.HeadTracker[msg.Person] = new Tracker() { person = msg, time = DateTime.Now, item = null, tracked = DateTime.Now };`
            `}`
        `}catch(Exception ex)`
        `{`
            `Debug.LogError(ex.ToString());`
        `}`
    `}`

    `// Update is called once per frame`
    `void Update () {`
        `List<ulong> oldKeys = new List<ulong>();`
        `ulong trackingid = 0;`
        `//List<ulong> keys = new List<ulong>();`
        `DateTime firstTracked = DateTime.MaxValue;`

        `// remove people we havent seen within the tracking interva`
        `foreach(ulong key in this.HeadTracker.Keys)`
        `{`
            `if(DateTime.Now.Subtract(this.HeadTracker[key].time).TotalSeconds > this._trackingTime)`
            `{`
                `oldKeys.Add(key);`
                `GameManager.Destroy(this.HeadTracker[key].item);`
                `//this.HeadTracker.Remove(key);                `
            `}`
        `}`

        `foreach(ulong k in oldKeys)`
        `{`
            `Log(String.Format("Removing: {0})", k));`
            `this.HeadTracker.Remove(k);`
        `}`

        `// update the people`
        `foreach (Tracker tracker in this.HeadTracker.Values)`
        `{`
            `if(tracker.tracked < firstTracked)`
            `{`
                `firstTracked = tracker.tracked;`
                `trackingid = tracker.person.Person;`
            `}`
            
            `if (tracker.item == null)`
            `{`
                `tracker.item = GameObject.CreatePrimitive(PrimitiveType.Sphere);`
            `}`

            `// set the location attributes`
            `tracker.item.transform.position = this._movementMultiplier *  (new Vector3(tracker.person.X * this._xMultiplier, tracker.person.Y * this._yMultiplier, tracker.person.Z * this._zMultiplier));           `
        `}`
        
        `if (trackingid > 0 && this._watcher != null)`
        `{`
            `Transform target = this.HeadTracker[trackingid].item.transform;`
            `Vector3 tVector = new Vector3(target.position.x * -1f, target.position.y, target.position.z);`
            
            `this._leftEye.gameObject.SetActive(true);`
            `this._rightEye.gameObject.SetActive(true);`
            `this._watcher.transform.LookAt(tVector);`

            `Log(String.Format("Tracking: [{0}]: {1}, {2}, {3}", new object[] { this.HeadTracker[trackingid].person, tVector.x, tVector.y, tVector.z }));`
        `}`
        `else`
        `{`
            `this._leftEye.gameObject.SetActive(false);`
            `this._rightEye.gameObject.SetActive(false);`

            `// bouncing head`
            `if (this._watcher.transform.position.y > .4f)`
            `{`
                `this._floatDirection = -1;`
            `}`
            `else if (this._watcher.transform.position.y < -.4f)`
            `{`
                `this._floatDirection = 1;`
            `}`

            `this._watcher.transform.position = new Vector3(this._watcher.transform.position.x, this._watcher.transform.position.y + (float)(this._floatDirection * .005), this._watcher.transform.position.z);`
        `}`

        
        
            
       
        
    `}`

    `public static void Log(string message)`
    `{`
        `Log(message, DateTime.Now);`
    `}`

    `public static void Log(string message, DateTime time)`
    `{`
        `string text = String.Format("{0}: {1}", time.ToString("yyyy.MM.dd HH:mm:ss.fff"), message);`
        `Debug.Log(text);`
    `}`

    `internal Dictionary<ulong, Tracker> HeadTracker`
    `{`
        `get`
        `{`
            `lock(this)`
            `{`
                `if(this._tracker == null)`
                `{`
                    `this._tracker = new Dictionary<ulong, Tracker>();`
                `}`
            `}`

            `return this._tracker;`
        `}`
    `}`
`}`

`[System.Serializable]`
`internal class HeadTrackingMsg`
`{`
    `public ulong Person;`
    `public float X;`
    `public float Y;`
    `public float Z;`
`}`

`internal class Tracker`
`{`
    `public DateTime tracked;`
    `public DateTime time;`
    `public GameObject item;`
    `public HeadTrackingMsg person;`
`}`

To get everything up and running first you need to start the notification service via the Windows form app.  Once you see the service has started fire up your unity application in full screen mode on your projector.  Then strategically place your Kinect senor underneath your display and you’re ready to go.  As people start to walk by the watcher will go into alert mode and follow them as they pass the display.  There are a loads of additional options you could add to change and or enhance the project such as setting some ghastly animations in the background or having multiple 3d models interact with the person passing the display.  So, feel free to grab the source code and make a creepy window display of your own.