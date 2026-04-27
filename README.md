# Rosbag Editor

If you need to:

- remove one or more topics from a [rosbag](http://wiki.ros.org/rosbag).
- change the duration of the rosbag (initial and final time).
- rename a topic.
- change the compression type.
- remove specific transformations from your **/tf**.
- preserve **/tf_static** when trimming the bag, even if the original static transforms
  were published before the selected output window.

and, most importantly:

- you dislike complicated [command line interfaces](http://wiki.ros.org/rosbag/Commandline#filter) as much as I do.

Then this application is the right for you.

![rosbag_editor](rosbag_editor.png)

To run it, use the command:

      rosrun rosbag_editor rosbag_editor

When `/tf_static` is part of the selected output topics, the saved bag rewrites the
static transforms at the beginning of the trimmed window so downstream tools keep
their frame tree intact.



