```go
package common

import (
	"bytes"
	"encoding/json"
	"fmt"
	"io/ioutil"
	"net"
	"net/mail"
	"net/smtp"
	"strconv"
	"strings"
	"time"

	"github.com/sirupsen/logrus"
)

const (
	format = "20060102 15:04:05"
)

// mailHook to sends logs by email with authentication.
type mailHook struct {
	appName       string
	emailHost     string
	emailPort     int
	emailFrom     *mail.Address
	emailTos      []string
	emailUserName string
	emailPassword string
	buff          *bytes.Buffer
	count         int
	limit         int
}

// newMailAuthHook creates a hook to be added to an instance of logger.
func newMailAuthHook(app string, host string, port, limit int, from string, username string, password string, to []string) (*mailHook, error) {
	// Check if server listens on that port.
	conn, err := net.DialTimeout("tcp", host+":"+strconv.Itoa(port), 3*time.Second)
	if err != nil {
		return nil, err
	}
	defer conn.Close()

	// Validate sender and recipient
	sender, err := mail.ParseAddress(from)
	if err != nil {
		return nil, err
	}
	for _, v := range to {
		_, err := mail.ParseAddress(v)
		if err != nil {
			return nil, fmt.Errorf("%s 不是有效的邮箱:%s", v, err)
		}
	}

	return &mailHook{
		appName:       app,
		emailHost:     host,
		emailPort:     port,
		emailFrom:     sender,
		emailTos:      to,
		emailUserName: username,
		emailPassword: password,
		buff:          bytes.NewBufferString(""),
		limit:         limit,
		count:         0,
	}, nil
}

// Fire is called when a log event is fired.
func (hook *mailHook) Fire(entry *logrus.Entry) error {
	if isCallerIn(entry, "/report/", "/user/", "/auth/", "/alert/") {
		hook.storeError(entry)
	}
	if hook.count < hook.limit {
		return nil
	}
	return hook.sendEmail()
}

func isCallerIn(entry *logrus.Entry, modules ...string) bool {
	for _, v := range modules {
		return strings.Contains(entry.Caller.File, v)
	}
	return false
}

// Levels returns the available logging levels.
func (hook *mailHook) Levels() []logrus.Level {
	return []logrus.Level{
		logrus.PanicLevel,
		logrus.FatalLevel,
		logrus.ErrorLevel,
	}
}
func (hook *mailHook) storeError(entry *logrus.Entry) {
	body := entry.Time.Format(format) + " - " + entry.Message
	hook.buff.WriteString(body)
	fields, _ := json.MarshalIndent(entry.Data, "", "\t")
	hook.buff.Write(fields)
	hook.buff.Write([]byte("\r\n"))
	callers, _ := json.MarshalIndent(entry.Caller, "", "\t")
	hook.buff.Write(callers)
	hook.buff.Write([]byte("\r\n"))
	hook.count++
}

func (hook *mailHook) sendEmail() error {
	auth := smtp.PlainAuth("", hook.emailUserName, hook.emailPassword, hook.emailHost)

	subject := hook.appName + " - " + time.Now().Format(format)
	body, _ := ioutil.ReadAll(hook.buff)
	hook.buff.Reset()
	contents := fmt.Sprintf("Subject: %s\r\n\r\n%s", subject, body)
	hook.count = 0
	message := bytes.NewBufferString(contents)

	// Connect to the server, authenticate, set the sender and recipient,
	// and send the email all in one step.
	err := smtp.SendMail(
		hook.emailHost+":"+strconv.Itoa(hook.emailPort),
		auth,
		hook.emailFrom.Address,
		hook.emailTos,
		message.Bytes(),
	)
	if err != nil {
		return err
	}
	return nil
}

```