_This is Part 6 of a series describing how to build an application in .NET using the [Command-Query Responsibility Segregation](http://martinfowler.com/bliki/CQRS.html) and [Event Sourcing](http://martinfowler.com/eaaDev/EventSourcing.html) patterns, as well as the [CQRS.NET]. [Click here for Part 1](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES)._

We've already dealt with commands and events that create new and update existing `Aggregate Roots` in [Part 2](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES-Part-2:-Handling-Commands-and-Events) and [Part 4](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES-Part-4:-More-Events-and-Summary) and how to be more informative in [Part 5](https://github.com/Chinchilla-Software-Com/CQRS/wiki/A-Beginner's-Guide-To-Implementing-CQRS-ES-Part-5:-Informative-thinking). Now we can look at moving from the console to the Web.

# Adding a web interface.
Let's imagine that we want to provide the same functionality in a website. First we'd start by adding a website project to our solution, selecting MVC for this sample with no authentication or test project for simplicity.

![New web project dialog](https://raw.githubusercontent.com/Chinchilla-Software-Com/CQRS/master/wiki/IntroWebAddDialog.png)

Next we add the following `nuget packages`:
* `Cqrs.NET`
* `EntityFramework`

Followed by the following `GAC references`:
* `System.Data.Linq`
* `System.Web.Http`
* `System.Web.Http.WebHost`
* `System.Net.Http.Formatting`
* AND Reference your console application.

Update our web.config to match our app.config paying attention to the following sections:
* add `configSections`
* add `LoggerSettings`
* Merge the `appSettings`
* add `connectionStrings`
* add `entityFramework`

Update the `Global.asax.cs` as follows:

	using System;
	using System.Web;
	using System.Web.Http;
	using System.Web.Mvc;
	using System.Web.Optimization;
	using System.Web.Routing;
	using cdmdotnet.Logging;
	using Cqrs.Configuration;
	using Newtonsoft.Json;
	using Newtonsoft.Json.Serialization;

	public class MvcApplication : HttpApplication
	{
		private SampleRuntime<string, CreateMovieCommandHandler> SampleRuntime { get; set; }

		protected void Application_Start()
		{
			SampleRuntime = new SqlSampleRuntime<string, CreateMovieCommandHandler>();
			AreaRegistration.RegisterAllAreas();
			FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
			RouteConfig.RegisterRoutes(RouteTable.Routes);
			BundleConfig.RegisterBundles(BundleTable.Bundles);

			var formatter = GlobalConfiguration.Configuration.Formatters.JsonFormatter;
			formatter.SerializerSettings = new JsonSerializerSettings
			{
				Formatting = Formatting.Indented,
				TypeNameHandling = TypeNameHandling.Objects,
				ContractResolver = new CamelCasePropertyNamesContractResolver()
			};
		}

		protected void Application_BeginRequest(object sender, EventArgs e)
		{
			Cqrs.Configuration.DependencyResolver.Current.Resolve<ICorrelationIdHelper>().SetCorrelationId(Guid.NewGuid());
		}

		protected void Application_End(object sender, EventArgs e)
		{
			SampleRuntime.Dispose();
		}
	}

Simply put this adds the sample runtime to the website. The only new concept here is the content of the `Application_BeginRequest` method. One of the great feature of CQRS.NET is that it will correlate/group together all events that are triggered/raised as a result a single command. With this feature you can see EVERYTHING that happens as a result of sending a command. A great tool to have while debugging. The call to `SetCorrelationId` is what does this for us.

*Note* Make sure you don't remove the namespace from the `Global.asax.cs` file or you MVC application won't load.

# Added MVC controllers and views
We now add a little basic UI in the form of a blank controller as follows

	using System.Collections.Generic;
	using System.Web.Mvc;
	using Cqrs.Commands;
	
	public class MoviesController : Controller
    {
		private static ICommandPublisher<string> CommandPublisher { get; set; }

		static MoviesController()
		{
			CommandPublisher = Cqrs.Configuration.DependencyResolver.Current.Resolve<ICommandPublisher<string>>();
		}

        public ActionResult Index()
        {
            return View();
        }
    }

Add a new view `Views/Movies/Index` as follows:

	@{
	    ViewBag.Title = "Movies";
	}

	@section scripts {
		<script type="text/javascript" src="~/Scripts/movies.js"></script>
	}

	<div class="jumbotron">
	    <h1>My Movies</h1>
	</div>

	<div id="myMovies">
	</div>

Add a new, empty javascript file `Scripts/movies.js`. This doesn't need any content just yet.

Finally update the menu in `Views/Shared/_Layout.cshtml` as follows:
`
<!-- html -->
	<li>@Html.ActionLink("Home", "Index", "Home")</li>

	<li>@Html.ActionLink("Movies", "Index", "Movies")</li>

	<li>@Html.ActionLink("About", "About", "Home")</li>

	<li>@Html.ActionLink("Contact", "Contact", "Home")</li>
`

At this point you will have a blank view accessible from the main menu at the top of the page.

# Add Web based logic

Now update the controller as follows to have the same logic as our console `program.cs` file:

	using System;
	using System.Collections.Generic;
	using System.Data.Linq;
	using System.Linq;
	using System.Net;
	using System.Web.Mvc;
	using Cqrs.Commands;
	
	public class MoviesController : Controller
    {
		private static ICommandPublisher<string> CommandPublisher { get; set; }

		static MoviesController()
		{
			CommandPublisher = Cqrs.Configuration.DependencyResolver.Current.Resolve<ICommandPublisher<string>>();
		}

        public ActionResult Index()
        {
            return View();
        }

		public ActionResult GetAllMovies()
		{
			IEnumerable<MovieEntity> movies;
			using (DataContext dbDataContext = new DataContext(System.Configuration.ConfigurationManager.ConnectionStrings["MoviesDataStore"].ConnectionString))
			{
				movies = dbDataContext.GetTable<MovieEntity>().ToList();
			}

			return Json(movies, JsonRequestBehavior.AllowGet);
		}

		[HttpPost]
		public ActionResult AddMovie(string title, int duration)
		{
			CommandPublisher.Publish(new CreateMovieCommand(title, DateTime.Now, duration));

			return new HttpStatusCodeResult(HttpStatusCode.Accepted);
		}

		[HttpPost]
		public ActionResult RenameMovie(Guid rsn, string newTitle)
		{
			CommandPublisher.Publish(new UpdateMovieTitleCommand(rsn, newTitle));

			return new HttpStatusCodeResult(HttpStatusCode.Accepted);
		}
	}

And update our `movies.js` javascript file as follows:

	var getAllMovies = function () {
		$.get("/Movies/GetAllMovies")
			.then(function (data) {
				var newTable = $("<table id='movieTable' width='100%'><thead><tr><th>Title</<th><th>Running Time</<th></tr></thead><tbody id='movieTBody'></tbody></table>");
				$("#myMovies").html("").append(newTable);
				var movieTBody = $("#movieTBody");
				$(data).each(function (index, item) {
					movieTBody.append("<tr><td><a href='javascript:renameMovie(\"" + item.Rsn + "\")'>" + item.Title + "</a></td><td>" + item.RunningTimeMinutes + "</td></tr>");
				});
				newTable.append("<tfoot><tr><td colspan='2'><a href='javascript:addMovie()'>Add a new movie</a></td></tr><tfoot>");
			});
	};

	var renameMovie = function(rsn) {
		var newTitle = window.prompt("Enter new movie title");
		if (newTitle == null)
			return;
		$.ajax({
			url: "/Movies/RenameMovie/" + rsn.replace(/-/gi, ""),
			data: { "newTitle": newTitle },
			type: 'POST'
		})
		.then(function () { getAllMovies(); });
	}

	var addMovie = function () {
		var title = window.prompt("Enter the title for a new movie.");
		if (title == null)
			return;
		var durationValue = window.prompt("Enter the duration (how long) in minutes, the new movie runs for.");
		if (durationValue == null)
			return;
		var duration = parseInt(durationValue);
		$.ajax({
			url: "/Movies/AddMovie",
			data: { "title": title, "duration": duration },
			type: 'POST'
		})
		.then(function () { getAllMovies(); });
	}

	$(function () {
		getAllMovies();
	});

This adds very basic UI logic utilising JQuery to make calls to the newly created MVC controller that has the same logic as our console application.

Here you'll see that after each call to the API we are reloading the movies. This is NOT a guaranteed call to make though once we move into a asynchronous environment. A better way to handle this will be in a similar way to how we handled feedback in the console... as a result of an event. With that in-mind, lets move to SignalR as a mechanism to send feedback down to the browser.

Finally add a new route for our update API calls as follows in file `App_Start/RouteConfig.cs`:

	using System;
	using System.Web.Mvc;
	using System.Web.Routing;

	public class RouteConfig
	{
		public static void RegisterRoutes(RouteCollection routes)
		{
			routes.IgnoreRoute("{resource}.axd/{*pathInfo}");

			routes.MapRoute(
				name: "Cqrs",
				url: "{controller}/{action}/{rsn}",
				defaults: new { controller = "Home", action = "Index", rsn = Guid.Empty }
			);

			routes.MapRoute(
				name: "Default",
				url: "{controller}/{action}/{id}",
				defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
			);
		}
	}

# Real-time events.

The final modification to this would be to add real-time events into the application. We'll do this via SignalR.

Add the following nuget packages:
* Cqrs.WebApi
* Microsoft.AspNet.SignalR.JS
* Microsoft.AspNet.SignalR

Update the global.asax.cs file as follows:

	using System;
	using System.Web;
	using System.Web.Http;
	using System.Web.Mvc;
	using System.Web.Optimization;
	using System.Web.Routing;
	using cdmdotnet.Logging;
	using cdmdotnet.StateManagement;
	using Cqrs.Authentication;
	using Cqrs.Bus;
	using Cqrs.Configuration;
	using Cqrs.Events;
	using Cqrs.WebApi.Events.Handlers;
	using Cqrs.WebApi.SignalR.Hubs;
	using Newtonsoft.Json;
	using Newtonsoft.Json.Serialization;

	public class MvcApplication : HttpApplication
	{
		private SampleRuntime<string, CreateMovieCommandHandler> SampleRuntime { get; set; }

		protected void Application_Start()
		{
			SampleRuntime = new SqlSampleRuntime<string, CreateMovieCommandHandler>();
			AreaRegistration.RegisterAllAreas();
			FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
			RouteConfig.RegisterRoutes(RouteTable.Routes);
			BundleConfig.RegisterBundles(BundleTable.Bundles);

			var formatter = GlobalConfiguration.Configuration.Formatters.JsonFormatter;
			formatter.SerializerSettings = new JsonSerializerSettings
			{
				Formatting = Formatting.Indented,
				TypeNameHandling = TypeNameHandling.Objects,
				ContractResolver = new CamelCasePropertyNamesContractResolver()
			};

			var eventHandlerRegistrar = Cqrs.Configuration.DependencyResolver.Current.Resolve<IEventHandlerRegistrar>();
			var proxy = new GlobalEventToHubProxy<string>
			(
				Cqrs.Configuration.DependencyResolver.Current.Resolve<ILogger>(),
				new NotificationHub(Cqrs.Configuration.DependencyResolver.Current.Resolve<ILogger>(), Cqrs.Configuration.DependencyResolver.Current.Resolve<ICorrelationIdHelper>()),
				new AuthenticationTokenHelper<string>(Cqrs.Configuration.DependencyResolver.Current.Resolve<IContextItemCollectionFactory>())
			);
			eventHandlerRegistrar.RegisterGlobalEventHandler<IEvent<string>>(proxy.Handle, false);
		}

		protected void Application_BeginRequest(object sender, EventArgs e)
		{
			Cqrs.Configuration.DependencyResolver.Current.Resolve<ICorrelationIdHelper>().SetCorrelationId(Guid.NewGuid());
		}

		protected void Application_End(object sender, EventArgs e)
		{
			SampleRuntime.Dispose();
		}
	}

The main addition here is a call to manually register an instance of the `GlobalEventToHubProxy` via the `RegisterGlobalEventHandler` method. This will automatically respond to all events published. 

Update the `Index.cshtml` view as follows:

	@{
		ViewBag.Title = "Movies";
	}

	@section scripts {
		<script type="text/javascript" src="~/Scripts/movies.js"></script>
		<!--Reference the SignalR library. -->
		<script src="~/Scripts/jquery.signalR-2.2.2.min.js"></script>
		<!--Reference the autogenerated SignalR hub script. -->
		<script src="~/signalr/hubs"></script>
	}

	<div class="jumbotron">
		<h1>My Movies</h1>
	</div>

	<div id="myMovies">

	</div>

Note the addition of SignalR scripts. Then update the `movie.js` file as follows:

	var getAllMovies = function () {
		$.get("/Movies/GetAllMovies")
			.then(function (data) {
				var newTable = $("<table id='movieTable' width='100%'><thead><tr><th>Title</<th><th>Running Time</<th></tr></thead><tbody id='movieTBody'></tbody></table>");
				$("#myMovies").html("").append(newTable);
				var movieTBody = $("#movieTBody");
				$(data).each(function (index, item) {
					movieTBody.append("<tr><td><a href='javascript:renameMovie(\"" + item.Rsn + "\")'>" + item.Title + "</a></td><td>" + item.RunningTimeMinutes + "</td></tr>");
				});
				newTable.append("<tfoot><tr><td colspan='2'><a href='javascript:addMovie()'>Add a new movie</a></td></tr><tfoot>");
			});
	};

	var renameMovie = function(rsn) {
		var newTitle = window.prompt("Enter new movie title");
		if (newTitle == null)
			return;
		$.ajax({
			url: "/Movies/RenameMovie/" + rsn.replace(/-/gi, ""),
			data: { "newTitle": newTitle },
			type: 'POST'
		});
	}

	var addMovie = function () {
		var title = window.prompt("Enter the title for a new movie.");
		if (title == null)
			return;
		var durationValue = window.prompt("Enter the duration (how long) in minutes, the new movie runs for.");
		if (durationValue == null)
			return;
		var duration = parseInt(durationValue);
		$.ajax({
			url: "/Movies/AddMovie",
			data: { "title": title, "duration": duration },
			type: 'POST'
		});
	}

	$(function () {
		getAllMovies();
	});

	$(function () {
		var eventHandlers =
		{
			"Intro.MovieCreatedEvent": function(eventData) {
				getAllMovies();
			},
			"Intro.MovieTitleUpdatedEvent": function(eventData) {
				getAllMovies();
			}
		};

		// Reference the auto-generated proxy for the hub.  
		var notifications = $.connection.notificationHub;
		// Create a function that the hub can call back to display messages.
		notifications.client.notifyEvent = function (event) {
			eventHandlers[event.Type](event.Data);
		};
		$.connection.hub.qs = { "X-Token" : "SampleUser"}
		$.connection.hub.start();
	});
	// This optional function html-encodes messages for display in the page.
	function htmlEncode(value) {
		var encodedValue = $('<div />').text(value).html();
		return encodedValue;
	}

Here you will see we've added some function to respond to our events... although they simply reload the data, you could do anything you want to with the data passed in. We've also removed the manual calls to `getAllMovies()` that we previously added. The final step to make this all work is to decorate our events indicating we want to send them to the browser... not all events will want to be sent to the user after all. Add the `NotifyEveryoneEvent` attribute to both the `MovieTitleUpdatedEvent` and `MovieCreatedEvent` events.

The next article takes a deeper step, [interchangeable storage](https://github.com/Chinchilla-Software-Com/CQRS/wiki/Editing-A-Beginner's-Guide-To-Implementing-CQRS-ES-Part-7:-Interchangeable-Storage-with-Repositories).