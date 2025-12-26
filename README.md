Download Link: https://assignmentchef.com/product/SOLVED-Homework-8-Shapes-Pho

<p></p>
<p>
	<strong><span>Homework 8: Shapes Photo Album Part 1</span></strong>
</p>
<p>
	<strong>Shapes Photo Album Part 1: The Model</strong>
</p>
<p>
	<strong>The Shapes Photo Album: Part 1</strong>
</p>
<p>
	This assignment starts with a context of the application, followed by an outline of what you must achieve. It is a relatively open-ended assignment and does not spell out explicitly which interfaces, classes, methods and variables you need. Spend time understanding what the application must do, and then design your solution accordingly. This "open ended" approach is intentional, and allowing you freedom in your design decisions is important part of this assignment.
</p>
<p>
	<strong>Context</strong>
</p>
<p>
	Many of us use our phones (and cameras) to take pictures of friends and family members, and then share those pictures in photo albums - either online or in-person (with actual "photo books").
</p>
<p>
	Pictures can be used to succinctly and effectively illustrate many things. For example, a stationary histogram visually depicts the distribution of some data points. A histogram with moving bar heights visually depicts music (e.g. a music equalizer).
</p>
<p>
	In the next two assignments, we will build an application that helps to create a simple "photo album" from shapes. One of our main goals will be to practice the "separation of concerns" we've covered during lecture. We will support the description of data we want visualized and then have an application that renders the descriptive text properly in a variety of ways.
</p>
<p>
	<strong>Concept</strong>
</p>
<p>
	Informally using English, we could provide a description for one page of our photo album in a way similar to this:
</p>
<p>
	Create red rectangle R with corner at (200,200), width 50 and height 100
</p>
<p>
	Create blue oval C with center at (500,100), radius 60 and 30
</p>
<p>
	R moves to (300,300)
</p>
<p>
	C moves to (500,400)
</p>
<p>
	C changes from blue to green
</p>
<p>
	Take a Snapshot
</p>
<p>
	R changes width from 50 to 25
</p>
<p>
	These are descriptive commands that tell us, in sequence what things (shapes) to place on a logical canvas, where to place them, how to color (or resize) them, and when to "take a selfie" (snapshot) of the system.
</p>
<p>
	Our application may then use such a description to:
</p>
<p>
	• "Show" the photo album in various ways. Perhaps we simply want to view the sequence of changes in a spreadsheet, or perhaps we want to see each "snapshot" as a visual rendition of the shapes, on different pages of an electronic album.
</p>
<p>
	• Produce a verbose description for what the photo album will look like (for the visually impaired).
</p>
<p>
	• Other possibilities...
</p>
<p>
	<strong>The Shapes Photo Album</strong>
</p>
<p>
	We will build this application progressively using the classic Model-View-Controller architecture. In this assignment (Part 1) we will focus on the model of this application. There is no starter code for this assignment: you must use the above description and broad ideas to design the interface and implementation of the model. You are deliberately not being told about the specific details of what the controller and views will need or do. You are also not being told about how exactly the application will receive a description from the user (it would not be relevant to the model).
</p>
<p>
	Here are some aspects to think about:
</p>
<p>
	• What does the model represent? Remember: this is a shapes application, so think "application model" here.
</p>
<p>
	• The model should be able to support various kinds of 2D shapes, although currently we have described only rectangles and ovals.
</p>
<p>
	• The model should support adding various kinds of transformations to shapes, such as moving, changing color and scaling.
</p>
<p>
	• As you implement, remember to consider the client perspective (the person or class that is using the model).
</p>
<p>
	<strong>How is the photo album seen?</strong>
</p>
<p>
	One way the application may show the progression of creating the photo album is to produce a text description of the commands and the model state changes. Here is what a description might look like:
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (200.0,200.0), Width: 50.0, Height: 100.0, Color:
</p>
<p>
	(1.0,0.0,0.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,100.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	(NB: After moving and resizing and changing color of rectangle)
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (100.0,300.0), Width: 25.0, Height: 100.0, Color:
</p>
<p>
	(0.0,1.0,0.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,100.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)(NB: After moving Oval)
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (100.0,300.0), Width: 25.0, Height: 100.0, Color:
</p>
<p>
	(0.0,1.0,1.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,400.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	(NB: After removing the rectangle)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,400.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	(NB: Snapshots are similar to "still pictures" or selfies of the shape system)
</p>
<p>
	List of snapshots taken before reset: [2022-03-
</p>
<p>
	30T11:51:02.174193, 2022-03-30T11:51:02.246661, 2022-03-
</p>
<p>
	30T11:51:02.247210, 2022-03-30T11:51:02.247794]
</p>
<p>
	(NB: Snapshot details)
</p>
<p>
	Printing Snapshots
</p>
<p>
	Snapshot ID: 2022-03-30T11:51:02.174193
</p>
<p>
	Timestamp: 30-03-2022 11:51:02
</p>
<p>
	Description: After first selfie
</p>
<p>
	Shape Information:
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (200.0,200.0), Width: 50.0, Height: 100.0, Color:
</p>
<p>
	(1.0,0.0,0.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,100.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	Snapshot ID: 2022-03-30T11:51:02.246661
</p>
<p>
	Timestamp: 30-03-2022 11:51:02
</p>
<p>
	Description: 2nd selfie
</p>
<p>
	Shape Information:
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (100.0,300.0), Width: 25.0, Height: 100.0, Color:
</p>
<p>
	(0.0,1.0,0.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,100.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	Snapshot ID: 2022-03-30T11:51:02.247210
</p>
<p>
	Timestamp: 30-03-2022 11:51:02
</p>
<p>
	Description:
</p>
<p>
	Shape Information:
</p>
<p>
	Name: R
</p>
<p>
	Type: rectangle
</p>
<p>
	Min corner: (100.0,300.0), Width: 25.0, Height: 100.0, Color:
</p>
<p>
	(0.0,1.0,1.0)
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,400.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	Snapshot ID: 2022-03-30T11:51:02.247794
</p>
<p>
	Timestamp: 30-03-2022 11:51:02
</p>
<p>
	Description: Selfie after removing the rectangle from the picture
</p>
<p>
	Shape Information:
</p>
<p>
	Name: O
</p>
<p>
	Type: oval
</p>
<p>
	Center: (500.0,400.0), X radius: 60.0, Y radius: 30.0, Color:
</p>
<p>
	(0.0,0.0,1.0)
</p>
<p>
	In short, it first describes the shapes that are part of the photo album and their details. Next it describes model state changes as the shapes are transformed/moved/removed. Each snapshot is a "freeze frame" of the model state - think of it as a "system selfie" - the picture captured is that of the shapes in their then-current locations (and state) and is analogous to a "page" in a photo album. You may think of the first part of this output as a “read-back” of the model state changes, perhaps for devices that cannot show the photo album visually, or for users who are visually impaired who have screen readers. The snapshots are historical "save points" that can be retrieved irrespective of the model state.
</p>
<p>
	<strong>What to do</strong>
</p>
<p>
	1. Design a model to represent a shapes photo album. This model may consist of one or more interfaces, abstract classes, concrete classes, enums, etc. Consider carefully what operations it should support. Create a high-level UML class diagram to represent your design.
</p>
<p>
	2. Think about and include in the model interface operations that you think are relevant and the model should offer.
</p>
<p>
	3. Document your model well. Be sure to document clearly what each method does, what purpose it serves and why it belongs in the model.
</p>
<p>
	4. Implement your model.
</p>
<p>
	5. Test your model.
</p>
<p>
	6. Implement the text output rendering of your model according to the format given in the previous section (How is the photo album seen?), so we can visualize your data.
</p>
<p>
	<strong>What to submit</strong>
</p>
<p>
	Submit any files created in this assignment, along with a text README file explaining your design, and your UML class diagram. Your README file and UML should give the graders quick insight into the purposes are for every class, interface, etc. that you include in your model. Verbosity is not a virtue here, so clear, concise documentation is better than reams of verbiage. Think of your graders as your users; help them so that they can quickly get a high-level overview of your solution and code.
</p>
<p>
	<strong>NB:</strong> The UML diagram and README do not replace the need for proper Javadoc!
</p>
<p>
	<strong>Grading</strong>
</p>
<p>
	Since this is an open-ended assignment with you making design trade-off decisions, there are no server-side tests. For this assignment, you will be graded on
</p>
<p>
	• the design of your model interface(s), in terms of clarity, flexibility, and how plausibly it will support needed functionality;
</p>
<p>
	• the appropriateness of your representation choices for the data (please comment on why you chose the representation you did in the code);
</p>
<p>
	• the forward thinking in your design, in terms of its flexibility, use of abstraction, etc.
</p>
<p>
	• the correctness and style. of your implementation, and
</p>
<p>
	• the comprehensiveness and relevance of your test coverage.
</p>
<p>
	<br>
</p>
<p>
	<br>
</p>

Contact Email: Contact@assignmentchef.com