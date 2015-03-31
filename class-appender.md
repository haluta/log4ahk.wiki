    ; -----------------------------------------------------------------
    ;   appender
    ; -----------------------------------------------------------------
    
    class appender
    {
      closed         := false
      filter         := ""
      layout         := ""
      name           := ""
      threshold      := ""
      requiresLayout := true
      
      __New(name = "")
      {
        this.name  := name
        if (this.requiresLayout)
        {
          this.layout := new log4ahk.layout
        }
      }
    
      doAppend(event)
      {
        if (this.closed)
        {
          return
        }
        if ((this.threshold != "") && (event.level < this.threshold))
        {
          return
        }
        this.append(event)
      }
    
      append(event)
      {
        this.text .= this.layout.format(event) . "`n"
      }
    }
