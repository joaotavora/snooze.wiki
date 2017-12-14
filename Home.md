Welcome to the snooze wiki! 

Here are some more details that are not specially clear or do not belong to snooze's documentation.


## Defining the root url

That's done with the variable `SNOOZE:*HOME-RESOURCE`. If you have an `index` route and set it to `:index`, that route will also be served on `/`.

## Redirection

It's a question of signalling a 303 with an appropriate Location: header value. I setup a helper function called redirect-to or something like that. This one is for hunchentoot but i suppose it's easy to write one for clack or anything else you use...

```
(defun redirect-to (url &optional
                          (format-control "Redirected")
                          format-args)
  (setf (hunchentoot:header-out :location) url)
  (snooze:http-condition 303
                         (format nil "~?" format-control format-args)))
```

and then in some route, say authenticate

```
(snooze:defroute authenticate (:post "*/*")
  (cond ((know-this-guy)
         (setup-some-session-info)
         (redirect-to "/"))
        (t
         (snooze:http-condition 403 "Unauthorized"))))
```

This depends on Hunchentoot or Clack, so doesn't really belong to Snooze.

## Debugging 

To debug a 500 error, you have several options:

    (setf snooze:*catch-errors* :verbose)

This will print a backtrace to your browser (as clack-errors does, so no need of it). But you also have

    (setf snooze:*catch-errors* nil)

This will let the error flow through snooze unfettered and possibly be caught by hunchentoot. But if you also

     (setf hunchentoot:*catch-errors-p* nil)

Then possibly the your Lisp debugger (SLIME or SLY) will be invoked.

All of this information is written down in the form of the docstrings of the functions in snooze's api.lisp. I recomend you read these docstrings from beginning to end (it's not a very large file). Along with the tutorial, they are the best and only documentation I have.

