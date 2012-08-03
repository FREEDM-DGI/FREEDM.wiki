This document was created in Notepad++, the word processor of choice for
students of computer science (who do not own Microsoft Office and refuse to use
Open Office).

=====================
Architectural Diagram
=====================

![architecture](http://i.imgur.com/ipC7K.png)

==========
XML Format
==========

    <root>
        <adapter type = "PSCAD">
            <host>r-facts3.device.mst.edu</host>
            <port>4000</port>
            <state buffer = "BUF1">
                <entry index = "1">
                    <type>Load</type>
                    <name>LOAD1</name>
                    <signal>drain</signal>
                    <value>5.0</value>
                </entry>
                ...
            </state>
            <command buffer = "BUF2">
                ...
            </command>
        </adapter>
        ...
    </root>


Open Questions
--------------
Should 'state' and 'command' be stored in disjoint locations?  That is to say,
if both `<state buffer = "BUF1">` and `<command buffer = "BUF1">`, should these
access the same or different buffers?  It would be easy to implement through
appending "STATE" and "COMMAND" to each identifier, but I am not sure which
approach makes more sense.

How should buffers shared by multiple adapters be handled?  It is clearly
possible for two different adapters to refer to "BUF1", but the device indices
across the two adapters would have to be non-overlapping which would make the
XML specification quite something.  Would it be better to assume buffers are
not shared across adapters, or attempt to improve that aspect of the spec?


Control Flow
------------
PosixMain will read the XML specification and parse the immediate children of
`<root>`.  For each adapter specified, PosixMain will determine the adapter type
and create the adapter on a separate thread.  The property\_tree rooted at the
`<adapter>` tag will be passed to the constructor of the adapter.

Each adapter constructor will determine its host and port and initiate the TCP
connection.  It will then send the `<state>` and `<command>` details to a base
IAdapter class that functions similar to the current PSCAD-Interface/CAdapter
class.

The IAdapter class will create a (or access an existing) CBuffer from the
CBufferManager class.  It will append to its private data the device signals
specified in the `<state>` or `<command>` specification.  It will also update the
CBufferManager for each device signal so the manager knows which buffer each
device signal resides in.

This control flow is almost identical to the current PSCAD-Interface.

=======
CBuffer
=======

    public:
        float operator[]( devsig )
        float operator[]( int )
        swap( vector<float> )
        vector<float> data()
    private:
        vector<float> m_data
        map<devsig,int> m_label


The current PSCAD-Interface uses a `map<devsig,float>` to store its data.  This
buffer uses a `vector<float>` instead since most of the adapters will deal with
byte streams of data and having a vector available eliminates the need to
reconstruct a buffer each time data must be sent or received.  While a vector
is not supported for socket operations, it works since the elements are stored
in consecutive memory locations and the address for the first element can be
easily determined through [0].

Accessors through both device signal and integer index are made available.  The
devices will have to access the data through device signal, whereas the RTDS
adapter does not even know the device signals of the data it handles.  The
set and get operations performed by each adapter will be accomplished through
either swap() and data() or `operator[]( devsig )`.


==============
CBufferManager
==============

Refer to the current PSCAD-Interface/CTableManager code:

    public:
        CBuffer & AsWriter( string )
        CBuffer & AsReader( string )
        SetData( devsig, float )
        float GetData( devsig )
    private:
        map<string,CBuffer> m_instance
        map<devsig,string> m_label
        shared_mutex m_mutex


Major Changes
-------------
The major difference from the CTableManager is the inclusion of SetData() and
GetData().  These two functions act on behalf of a device to access or update
its buffer elements.  A call to GetData() will refer to the m_label map to
determine which buffer the device signal is located it.  It will then access
that buffer within the CBufferManager and retrieve the element stored there,
which will be returned to the calling device.  The same holds for SetData().

Alternative Methods
-------------------
1.  It would be possible to have each device access its own buffer through the
AsWriter() and AsReader() functions.  However, this would require each device
to store the buffer name for each one of its device signals.  As device signals
could be stored in potentially different tables, the management of this data
would bloat the device classes.  It seems much cleaner to implement the details
inside of the CBufferManager.
2.  It would be possible for each device to store its own data.  However, this
has never been implemented and differs largely from the current stable
architecture.
3.  It would be possible for the CBufferManager to maintain a global table of
all of the data (like the current architecture for RTDS devices).  However,
this would just require additional overhead for a centralized table.  The
described architecture already stores all of the data inside of the buffer
manager as a distributed table.


===============
Device Creation
===============

Each device will access the CBufferManager (which is a singleton) and rely on
it to manage its data.  The device factory will no longer associate anything
with the device (structure goes away).