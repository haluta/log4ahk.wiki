    ; -----------------------------------------------------------------
    ;   logger
    ; -----------------------------------------------------------------
    
    class logger 
    {
      static LevelTrace := 12000
      static LevelDebug := 14000
      static LevelInfo  := 16000
      static LevelWarn  := 18000
      static LevelError := 20000
      static LevelFatal := 22000
      
      level     := ""
      name      := ""
      appenders := []
      parent    := ""
    
      __New(name = "")
      {
        this.name  := name
        appender := new log4ahk.appender
        this.appenders.Insert(appender)
      }
      
      trace(message)
      {
        this.log(this.LevelTrace, message)
      }     
      
      debug(message)
      {
        this.log(this.LevelDebug, message)
      } 
      
      info(message)
      {
        this.log(this.LevelInfo, message)
      }
      
      warn(message)
      {
        this.log(this.LevelWarn, message)
      }
      
      error(message)
      {
        this.log(this.LevelError, message)
      }
      
      fatal(message)
      {
        this.log(this.LevelFatal, message)
      }
    
      log(level, message) 
      {
        if (level >= this.EffectiveLevel())
        {
          ev := new log4ahk.event(this, level, message)
          this.callAppenders(ev)
        }
      }
      
      callAppenders(event)
      {
        for k, appender in this.appenders
        {
          appender.doAppend(event)
        }
        if IsObject(this.parent)
        {
          this.parent.callAppenders(event)
        }
      }
    
      EffectiveLevel() 
      {
        logger := this
        while IsObject(logger)
          if (logger.level != "")
          	return logger.level
          else
            logger := logger.parent
      }
  
      
      ; ******************************************
      ; *** Configuration methods              ***
      ; ******************************************
        
      addAppender(appender)
      {
        appenderName := appender.name
        this.appenders[appenderName] := appender
      }
      
      removeAllAppenders()
      {
        this.appenders := {}
      } 
      
      removeAppender(appender)
      {
        appenderName := appender.name
        this.appenders.Remove(appenderName)
      }
      
      isAttached(appender)
      {
        appenderName := appender.name
        return this.appenders.HasKey(appenderName)
      }
    }
