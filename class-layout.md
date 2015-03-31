    ; -----------------------------------------------------------------
    ;   layout
    ; -----------------------------------------------------------------
    
    class layout
    {
      format(event)
      {
        levelStr := this.Level2Name(event.level)
        time     := event.time
        tf       := "d. MMMM yyyy, HH:mm:ss"
        FormatTime ftime, %time%, %tf%
        msg := "LOG: " . ftime . " " . levelStr . " " . event.message
        return msg
      }
  
      Level2Name(level)
      {
        static LevelNames := { (log4ahk.logger.LevelTrace) : "TRACE"
                              ,(log4ahk.logger.LevelDebug) : "DEBUG"
                              ,(log4ahk.logger.LevelInfo)  : "INFO"
                              ,(log4ahk.logger.LevelWarn)  : "WARN"
                              ,(log4ahk.logger.LevelError) : "ERROR"
                              ,(log4ahk.logger.LevelFatal) : "FATAL"}
        return LevelNames[level]
      }
    }
  }

