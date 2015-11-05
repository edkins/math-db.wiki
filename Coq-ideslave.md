## Running Coq in ideslave mode

`coqtop -ideslave`

Note: `coqtop -v` returns this for me:

The Coq Proof Assistant, version 8.4pl4 (July 2014)
compiled on Jul 27 2014 23:12:44 with OCaml 4.01.0

## What's the point?

This allows you to write a process which communicates with coq. It's a slightly more structured way of doing this than simply piping to coqide and trying to parse what comes back. The disadvantages are that we need to figure out this otherwise undocumented interface, and that it might change between coq versions.

## How to snoop on the real coqide

`strace -e trace=write -e write=9 coqide`

The 9 in the above command may not be robust between versions; it's the filehandle used by coqide to talk to its socket.

## What to do with Coq in ideslave mode

You send a sequence of xml structures. Each time coq gets one, it will return with a response structure. If you're doing this by hand then you'll get this response a lot:

`<value val="fail">Incorrect query.</value>`

But with some coaxing, you can get it to do something more interesting. This isn't documented anywhere, so I got information by experimenting as well as [from here](http://coq-club.inria.narkive.com/aGFS1KGj/printing-a-structured-representation-of-a-prop) and [from here](https://github.com/coq/coq/blob/trunk/ide/interface.mli)

## Quitting

`<call val="quit"/>`

Response: `<value val="good"><unit/></value>`

## Listing the cases for a particular type

`<call val="mkcases">nat</call>`

Response (which I've prettified, the original just comes on one line)
`<value val="good">
  <list>
    <list><string>O</string></list>
    <list><string>S</string><string>x</string></list>
  </list>
</value>`

## Coq version string

`<call val="about"/>`

Response
`<value val="good">
   <coq_info>
     <string>8.4pl4</string>
     <string>20130425~2</string>
     <string>July 2014</string>
     <string>Jul 27 2014 23:12:44</string>
   </coq_info>
</value>`

## Interpreting commands, e.g. Check to check the type of an expression
`<call val="interp" id="0" raw="">Check 4.</call>`

Response
`<value val="good"><string>4
     : nat
</string></value>`


## Status of current proof
`<call val="status"><bool val="false"/></call>`

Response
`<value val="good">
  <status>
    <list><string>Top</string></list>
    <option val="none"/>
    <list/>
    <int>1</int>
    <int>-1</int>
  </status>
</value>`

### Hints
`<call val="hints"/>`

Response
`<value val="good"><option val="none"/></value>`

### Evars
`<call val="evars"/>`

Response
`<value val="good"><option val="none"/></value>`

