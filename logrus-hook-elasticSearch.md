```go
package common

import (
	"context"
	"encoding/json"
	"fmt"
	"github.com/sirupsen/logrus"
	"library/database/es"
	"log"
	"os"
	"strings"
	"time"
)

type esHook struct {
	cmd    string
	client *es.Client
}

func newEsHook(cfg Config) *esHook {
	esClient, err := es.New(cfg.Es.Addrs, cfg.Es.User, cfg.Es.Password, false)
	if err != nil {
		log.Fatal("failed to create Elastic V6 Client: ", err)
	}

	return &esHook{client: esClient, cmd: strings.Join(os.Args, " ")}
}

//Fire .
func (hook *esHook) Fire(entry *logrus.Entry) error {
	doc := newEsLog(entry)
	doc["cmd"] = hook.cmd
	go hook.sendEs(doc)
	return nil
}

//Levels .
func (hook *esHook) Levels() []logrus.Level {
	return []logrus.Level{
		logrus.PanicLevel,
		logrus.FatalLevel,
		logrus.ErrorLevel,
	}
}

func (hook *esHook) sendEs(doc appLogDocModel) {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("send entry to es failed: ", r)
		}
	}()
	_, err := hook.client.Index().Index(doc.indexName()).Type("_doc").BodyJson(doc).Do(context.Background())
	if err != nil {
		log.Println(err)
	}
}

type appLogDocModel map[string]interface{}

func newEsLog(e *logrus.Entry) appLogDocModel {
	ins := map[string]interface{}{}
	bs, err := json.Marshal(e.Data)
	if err != nil {
		log.Println(err)
	}
	ins["fields"] = string(bs)
	ins["time"] = time.Now().Local()
	ins["lvl"] = e.Level
	ins["message"] = e.Message
	ins["caller"] = fmt.Sprintf("%s:%d", e.Caller.File, e.Caller.Line)
	ins["coder"] = "null"
	for _, m := range []string{"/user/", "/report/", "/auth/", "/alert/"} {
		if strings.Contains(e.Caller.File, m) {
			ins["coder"] = "ericzhou"
			break
		}
	}
	return ins
}

// indexName 获取es的model.
func (m *appLogDocModel) indexName() string {
	return "logrus" + time.Now().Local().Format("2006-01-02")
}

```