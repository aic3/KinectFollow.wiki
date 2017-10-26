# No More Kinect
Talk about timing. Right as I was wrapping this up Microsoft announced that they are going to stop manufacturing the Kinect [https://gamerant.com/microsoft-kinect-production/](https://gamerant.com/microsoft-kinect-production/).  I think the device had a lot of potential but I can understand why they made the decision to stop making it.

# Summary
A few years ago, a colleague of mine setup a pretty nice [AtmosFX](https://atmosfx.com/) display in his front window for Halloween.  The setup consisted of a digital projector projecting onto a screen placed in front of the window.  Once you have the system in place you’ll have the illusion of a bunch of creepy creatures hovering in your window.

My wife and son have always enjoyed decorating for Halloween and this year he was interested in setting up an AtmosFX system as part of our display.  So, with a few searches and couple of mouse clicks later our system arrived at the door.  We decided to set it up on a Saturday afternoon and in less than 20 minutes we were in business.  We were all set with an array of ghoulish apparitions and creepy scenes to scare and delight passersby.

# The concept
I’ve always been a fan of the Microsoft Kinect platform and have had the opportunity to create a few home projects that have allowed me to explore some of the sensor’s capabilities. One of my favorite projects used a Kinect mounted on top of a servo powered base being driven by an Arduino processor. For that system I decided to use the head joint of a BodyFrame to instruct the servo to move to keep the Kinect centered on the detected person. It worked out quite well and when people entered the room the Kinect would appear to track them if they were in its field of vision. So, armed with that capability in combination with the ability to manipulate a large display in the window I thought it would be unnerving to have an inanimate object follow you as you walked by the display. All I needed was a way to project a hologram into the window and have it respond to the BodyFrame events fired from the Kinect.

With this goal in mid I started to conceptually piece together a solution that would allow me to create the display. First, I decided to use the Microsoft Kinect to detect the people walking by and update the locations of the subjects. Next, I figured I’d broadcast the events using a local SignalR service, this way I can use another application to react to the head tracking notifications. I chose Unity to provide the client visualization for two reasons. I had already had some experience using it on a few personal projects for HoloLens. Also, because it’s a perfect tool for managing and visualizing 3d applications. So, with that in mind all I had to do was connect my App in Unity to my SignalR head tracking server broadcasting events from the Kinect and we would be all set.

# The Monitor
If I were building this in a production environment to consume and broadcast events on a larger scale I would separate my Kinect detection ad SignalR management layers into different projects. But hey, since this is just for me to play around with for a weekend or so I decided to keep them in the same project, so don’t judge me. Or if it makes you feel better go ahead and judge I don’t care. Step one was to build my monitor class and have it fire off a delegate function when we found the head tracking joint in the BodyFrame stream. Then, I decided to pass a HeadTrackingNotification as a parameter to the delegate function allowing anything subscribed to it to receive the notification related to a detected a person.   

## [HeadTrackingNotification.cs](https://github.com/aic3/KinectFollow/blob/master/KinectMonitor/Services/HeadTrackingNotification.cs)
```cs
namespace KinectMonitor.Services
{
    public class HeadTrackingNotification
    {
        public ulong Person { get; set; }
        public float X { get; set; }
        public float Y { get; set; }
        public float Z { get; set; }
    }
}
```



# SignalR Server
I won’t cover every detail related to running SignalR in a Windows Form App.  If you want to go more in depth I’ll refer you to this post: [Using SignalR in WinForms and WPF](https://code.msdn.microsoft.com/Using-SignalR-in-WinForms-f1ec847b/view/SourceCode#content).  I kept the client notification simple using a basic SignalR Hub.

## [BodyHub.cs](https://github.com/aic3/KinectFollow/blob/master/KinectMonitor/Services/BodyHub.cs)
```cs

    public class BodyHub: Hub
    {    
        public void SendHeadTracking(HeadTrackingNotification notification)
        {
            this.Clients.All.headTracked(notification);
        }
    }

```

Everything is pulled together in the Windows Form App using the Start / Stop button event handlers.
## [Form1.cs](https://github.com/aic3/KinectFollow/blob/master/KinectMonitor/Form1.cs)
```cs
using KinectMonitor.Services;
using Microsoft.AspNet.SignalR.Client;
using System;
using System.Windows.Forms;

namespace KinectMonitor
{
    public partial class Form1 : Form
    {

        private Monitor _monitor = null;
        private SignalRServer _server = null;
        private string _hostUri = "http://localhost:8080";
        private IHubProxy _hubProxy = null;
        private HubConnection _hubConnection = null;
        private string _clienName = Environment.MachineName + "_0";

        public void StartMonitor()
        {
            if(this._monitor == null)
            {
                this._monitor = new Monitor();
                
                this._monitor.HeadTracked += _monitor_HeadTracked;
            }

            this._monitor.Start(0);
        }

        

        public void StartServer()
        {
            if (this._server == null)
            {
                this._server = new SignalRServer(this._hostUri);
            }

            this._server.Start();
        }

        private async void StartHubConnection()
        {
            if(this._hubConnection == null)
            {
                this._hubConnection = new HubConnection(this._hostUri);
                this._hubProxy = this._hubConnection.CreateHubProxy("BodyHub");

                // register the hub proxy
                this._hubProxy.On<string, string>("addMessage", (name, message) => {
                    this.Log(String.Format("Message received: {0}", message));
                });

                this._hubProxy.On<HeadTrackingNotification>("headTracked", (notification) => {
                    this.Log(String.Format("Head tracking received: {0}, {1}, {2}, {3}", notification.Person, notification.X, notification.Y, notification.Z));
                });

                try
                {
                    await this._hubConnection.Start();
                    this.Log("Connected to SignalR host");
                }
                catch (Exception ex)
                {
                    this.Log(String.Format( "Error attmpting to connect to SignalR host [{0}]. The message is: {1}", this._hostUri, ex.ToString()));
                }
            }
        }

        private void _monitor_HeadTracked(object sender, HeadTrackingNotification e)
        {          
            // send the notifcation
            if(this._hubProxy != null)
            {
                this._hubProxy.Invoke("SendHeadTracking", e);
            }
            else
            {
                this.Log("No proxy found!");
            }
        }

        private void _start_Click(object sender, EventArgs e)
        {
            this.StartServer();
            this.StartHubConnection();
            this.StartMonitor();
        }

        private void _stop_Click(object sender, EventArgs e)
        {
            this.StopMonitor();
            this.StopHubConnection();
            this.StopServer();
        }

    }
}
```

# The Client
Now that I had the server up and running firing off events for the head tracking items as they occur I needed to create a client to consume those events and visualize them on my display. So, after getting the head tracking service online I was ready to connect Unity client to the SignalR service. I figured this would be a slam dunk since there are many well defined integration patterns that use the SignalR Nuget client libraries but wait I didn’t account for the fact that Unity uses Mono underneath so no NuGet for me.  Fortunately, after a few searches I found the [SignalR client for .NET 2.0 by jenyayel](https://github.com/jenyayel/SignalR.Client.20).  

He has taken the time to compile the open source Signal R client using the .NET 2.0 libraries with NewtonSoft JSON as the underlying JSON library. I compiled the projects supplied by jenyayel and added them to the Unity asset library and just like that I had a SignalR client inside Unity.  Now all I had left was to do something with those head tracking notification messages in my Unity SignalR client.

To visualize the tracker, I decided to go with a free version of [Houdon’s Ecorche head](https://free3d.com/3d-model/houdons-ecorche-70135.html) I found over at Free3D.  It had the non-expressive look I was going for and the price was right. After adding it to the scene I trimmed off the base and added two red point lights by the eyes. The lights are going are there to be my visual hook to the scene with the idea being that when a passerby walks by the muted display the bright red lights will draw their attention to the display. Lastly, I setup a display camera approximately where I expected my subject to be in relation to the canvas.  

To finish it all up I created a script that instantiates an instance of the SignalR client and exposes several public properties that tie to the head and lights. I also added a few additional properties that allow you to exaggerate the movement of the watcher on the X and Y axis. This may help in selling the effect a bit more if the movement isn’t pronounced enough. Another point to remember is that the Kinect can fire events for up to six bodies but in this case, I only wanted to track one. I decided to accomplish this by only tracking the first person seen by the device and then locking on to another person only if I have not seen my tracking source for a specified interval. Two seconds seemed to work out well for me but just in case I wanted to change it later I made it a configurable variable on the client. Once the script was ready I attached it to an empty object created in the scene and assigned the relevant items in my scene to the script.

## [SignalRClient.cs](https://github.com/aic3/KinectFollow/blob/master/Watcher/Assets/Scripts/SignalRClient.cs)
```cs

// ref: https://github.com/jenyayel/SignalR.Client.20 
public class SignalRClient : MonoBehaviour {
    private int _floatDirection = 1;
    private HubConnection _hubConnection = null;
    private IHubProxy _proxy = null;
    private string _hubUri = "http://localhost:8080";
    private Dictionary<ulong, Tracker> _tracker = null;
    private ulong _lastTracked = 0;
    public float _movementMultiplier = 1;
    public float _xMultiplier = 1;
    public float _yMultiplier = 1;
    public float _zMultiplier = 1;
    public GameObject _watcher = null;
    public Camera _mainCamera = null;
    public Camera _displayCamera = null;
    public Light _leftEye = null;
    public Light _rightEye = null;
    public int _trackingTime = 2;
    public float _trackerXRotation = 0;

    // Use this for initialization
    void Start () {


        try
        {
            Log("Starting");

            this._hubConnection = new HubConnection(this._hubUri);
            this._proxy = this._hubConnection.CreateProxy("BodyHub");

            this._proxy.Subscribe("headTracked").Data += SignalRClient_Data;

            this._hubConnection.Start();

            this._mainCamera.enabled = false;
            this._displayCamera.enabled = true;

            Log("Started");
        }
        catch (Exception ex)
        {
            Log(ex.ToString());
        }
	}

    private void SignalRClient_Data(object[] obj)
    {
        try
        {

            HeadTrackingMsg msg = null;
            string json = String.Empty;
            
            json = obj[0].ToString();            
            msg = JsonUtility.FromJson<HeadTrackingMsg>(json);

            // store the tracking messages     
            if (this.HeadTracker.ContainsKey(msg.Person))
            {
                this.HeadTracker[msg.Person].person = msg;
                this.HeadTracker[msg.Person].time = DateTime.Now;
            }
            else
            {
                this.HeadTracker[msg.Person] = new Tracker() { person = msg, time = DateTime.Now, item = null, tracked = DateTime.Now };
            }
        }catch(Exception ex)
        {
            Debug.LogError(ex.ToString());
        }
    }

    // Update is called once per frame
    void Update () {
        List<ulong> oldKeys = new List<ulong>();
        ulong trackingid = 0;
        DateTime firstTracked = DateTime.MaxValue;

        // remove people we havent seen within the tracking interva
        foreach(ulong key in this.HeadTracker.Keys)
        {
            if(DateTime.Now.Subtract(this.HeadTracker[key].time).TotalSeconds > this._trackingTime)
            {
                oldKeys.Add(key);
                GameManager.Destroy(this.HeadTracker[key].item);
     
            }
        }

        foreach(ulong k in oldKeys)
        {
            Log(String.Format("Removing: {0})", k));
            this.HeadTracker.Remove(k);
        }

        // update the people
        foreach (Tracker tracker in this.HeadTracker.Values)
        {
            if(tracker.tracked < firstTracked)
            {
                firstTracked = tracker.tracked;
                trackingid = tracker.person.Person;
            }
            
            if (tracker.item == null)
            {
                tracker.item = GameObject.CreatePrimitive(PrimitiveType.Sphere);
            }

            // set the location attributes
            tracker.item.transform.position = this._movementMultiplier *  (new Vector3(tracker.person.X * this._xMultiplier, tracker.person.Y * this._yMultiplier, tracker.person.Z * this._zMultiplier));           
        }
        
        if (trackingid > 0 && this._watcher != null)
        {
            Transform target = this.HeadTracker[trackingid].item.transform;
            Vector3 tVector = new Vector3(target.position.x * -1f, target.position.y, target.position.z);
            
            this._leftEye.gameObject.SetActive(true);
            this._rightEye.gameObject.SetActive(true);
            this._watcher.transform.LookAt(tVector);

            Log(String.Format("Tracking: [{0}]: {1}, {2}, {3}", new object[] { this.HeadTracker[trackingid].person, tVector.x, tVector.y, tVector.z }));
        }
        else
        {
            this._leftEye.gameObject.SetActive(false);
            this._rightEye.gameObject.SetActive(false);

            // bouncing head
            if (this._watcher.transform.position.y > .4f)
            {
                this._floatDirection = -1;
            }
            else if (this._watcher.transform.position.y < -.4f)
            {
                this._floatDirection = 1;
            }

            this._watcher.transform.position = new Vector3(this._watcher.transform.position.x, this._watcher.transform.position.y + (float)(this._floatDirection * .005), this._watcher.transform.position.z);
        }


    }


}

```

To get everything up and running first you need to start the notification service via the Windows Form App. Once you see the service has started fire up your unity application in full screen mode on your projector. Then strategically place your Kinect senor underneath your display and you’re ready to go. As people start to walk by the watcher will go into alert mode and follow them as they pass the display. Of course, there are a bunch of additional options you could add to change and or enhance the project such as setting some ghastly animations in the background or having multiple 3d models interact with the person passing the display. So, feel free to grab the source code and make a creepy window displays of your own.