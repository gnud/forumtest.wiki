Dock on the bottom, which can be collapsed, will contain recent posts for the current topic, and tabs to change the topic, or add another topic tab.

At each moment, only x posts for y topics will be kept in memory, every older will be purge, using some library similar to memcache (e.g: https://github.com/pamelafox/lscache). A math formula will be forged that will calculate the browser limits. 